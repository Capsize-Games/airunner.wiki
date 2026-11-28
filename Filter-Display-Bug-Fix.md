# Filter Display Bug Investigation and Fix

> **Deprecated (historical log):** The Qt canvas, filter window, and layer scene described below were retired with the desktop GUI. They do not exist in the current headless service. The current filter metadata lives in `services/src/airunner_services/bootstrap/imagefilter_bootstrap_data.py` (`pixel_art` `number_of_colors` is seeded as `24`, int, range 2-1024). This page is kept only as a historical investigation record; do not use it as current documentation. See [Filters](Filters.md).

## Summary

**Issue**: All filters (pixel art, color balance, brightness, etc.) failed to visually update images on the canvas despite executing successfully.

**Root Cause**: The canvas filter pipeline was not updated to work with the new layer system introduced in recent canvas refactors. Filters updated the legacy `self.item` which didn't exist when layers were present.

**Fix**: Updated `_update_or_create_item()` in `CanvasSceneManagementMixin` to check for active layer items first, falling back to legacy system for backward compatibility.

**Impact**: All filters now work correctly with both the new layer system and legacy single-item system.

---

## Investigation Timeline

### Initial Report
User reported: "pixel art filter on the image nothing happens" - clicking the filter button resulted in no visual change.

### Initial Findings
1. **Database Corruption Discovered**: `number_of_colors` parameter stored as `0.0` (float) instead of `24` (int)
2. **Invalid Range**: Parameter range was `-1.0` to `1.0` instead of `2` to `256`
3. **Buggy Migration**: Migration `449cbcdca2c4` had incorrect query that corrupted filter values

### Database Fixes Applied
1. Fixed migration to use proper `filter_id` scoping
2. Created `fix_all_filters.py` to reset corrupted values to bootstrap defaults
3. Added type conversion (`int()`) to `PixelFilter` for all parameters
4. Fixed `settings_key` property resolution in `custom_scene.py`
5. Created comprehensive test suite (34 tests, all passing)

### Continued Investigation
After database fixes and restart, user reported: **"none of the filters are changing the image"**

This revealed a **deeper systemic issue** - the problem wasn't specific to pixel art filter, but affected the entire filter display pipeline.

### Breakthrough
User noted: "might have something to do with the scene / canvas refactors"

This led to tracing the image display pipeline:
```
FilterWindow → filter.filter() → _load_image_from_object() → _add_image_to_scene() → _update_or_create_item()
```

Discovery: Logs showed `"Filter applied successfully"` but image didn't update visually. The filter logic worked perfectly in unit tests, so the issue was in the display layer.

---

## Technical Root Cause

### Canvas Architecture Evolution

**Legacy System** (old approach):
- Single `self.item` (LayerImageItem) for drawing pad
- Created in `CanvasItemManagementMixin.set_item()`
- Updated via `_update_existing_item_image()`

**New System** (current approach):
- Multiple layers in `_layer_items` dict
- Each layer has its own `LayerImageItem`
- Active layer retrieved via `_get_active_layer_item()`
- Items updated via `updateImage(QImage)` method

### The Bug

In `CanvasItemManagementMixin.set_item()` (lines 74-75):
```python
# Check if we have layer items - if so, don't use the old drawing pad item system
if len(self._layer_items) > 0:
    return  # Skip creating self.item
```

When layers exist, `self.item` is never created, leaving it as `None`.

In `CanvasSceneManagementMixin._update_or_create_item()` (OLD version):
```python
def _update_or_create_item(self, image, root_point, canvas_offset):
    if self.item:
        # Update legacy item
        q_image = self._convert_and_cache_qimage(image)
        if q_image is not None and not q_image.isNull():
            self._update_existing_item_image(q_image)
        self._update_item_position(root_point, canvas_offset)
    else:
        # Just set property - no visual update!
        self.current_active_image = image
```

**Why It Failed**:
1. Layers exist → `self.item = None`
2. Filter executes → creates `filtered_image`
3. `_update_or_create_item()` checks `if self.item` → False
4. Takes else branch → sets `self.current_active_image = image`
5. Property setter triggers **database persistence** via debounced timer
6. But **NOT scene rendering** - no visual update!
7. Result: Filter data saved to DB, but canvas still shows original image

---

## The Fix

### Code Changes

**File**: `src/airunner/components/art/gui/widgets/canvas/mixins/canvas_scene_management_mixin.py`

**Method**: `_update_or_create_item()`

**New Implementation**:
```python
def _update_or_create_item(
    self, image: Image.Image, root_point: QPoint, canvas_offset: QPoint
) -> None:
    """Update existing item or create new one.
    
    Handles both the new layer-based system and legacy single-item system.
    Priority: active layer item > self.item > fallback to setting property.
    """
    # Try layer system first (new approach)
    active_layer_item = self._get_active_layer_item()
    if active_layer_item is not None:
        q_image = self._convert_and_cache_qimage(image)
        if q_image is not None and not q_image.isNull():
            try:
                active_layer_item.updateImage(q_image)
                self.logger.info("Updated active layer item with filtered image")
                # Also update current_active_image for consistency
                self.current_active_image = image
            except Exception as e:
                self.logger.error(f"Failed to update layer item: {e}")
        else:
            self.logger.warning("Skipped layer updateImage due to null QImage")
        return
    
    # Fall back to legacy single-item system
    if self.item:
        q_image = self._convert_and_cache_qimage(image)
        if q_image is not None and not q_image.isNull():
            self._update_existing_item_image(q_image)
        else:
            self.logger.warning("Skipped updateImage due to null QImage")
        self._update_item_position(root_point, canvas_offset)
    else:
        # No item exists - just set the property
        self.current_active_image = image
```

### Key Design Decisions

1. **Priority Order**: Layer system → Legacy system → Property fallback
2. **Backward Compatibility**: Preserves all existing behavior for legacy system
3. **Consistency**: Updates both layer item AND property when using layers
4. **Error Handling**: Graceful handling of deleted items and conversion failures
5. **Logging**: Enhanced logging for debugging ("Updated active layer item with filtered image")

### Integration Points

**Method Used**: `_get_active_layer_item()`
- Defined in `CanvasLayerMixin`
- Retrieves the `LayerImageItem` for currently selected layer
- Returns `None` if no layer selected or not found

**Method Used**: `updateImage(QImage)`
- Method on `LayerImageItem` class
- Updates the visual representation on canvas
- Same method used by undo/redo system (see `CanvasHistoryMixin` line 163)

---

## Testing

### Unit Tests

**File**: `src/airunner/components/art/gui/widgets/canvas/mixins/tests/test_canvas_scene_management_mixin.py`

**Coverage**:
1. `test_update_active_layer_item_success`: Verifies layer item updated when it exists
2. `test_fallback_to_self_item_when_no_layer`: Verifies legacy system still works
3. `test_property_fallback_when_no_items`: Verifies edge case handling
4. `test_null_qimage_handling_for_layer`: Verifies error handling for conversion failures
5. `test_layer_update_exception_handling`: Verifies graceful handling of deleted items

**Results**: All 5 tests passing ✅

### Integration Tests

**File**: `src/airunner/components/art/gui/widgets/canvas/mixins/tests/test_filter_display_integration.py`

**Coverage**:
1. `test_filter_updates_layer_in_real_workflow`: Full workflow with layer system
2. `test_filter_with_legacy_system_still_works`: Backward compatibility test

**Results**: All 2 tests passing ✅

---

## Verification Steps

### Manual Testing Procedure

1. **Start fresh airunner**:
   ```bash
   airunner
   ```

2. **Load or generate an image** on the canvas

3. **Verify layers exist**:
   - Check that layer panel shows active layers
   - Confirm you're in the new layer system mode

4. **Apply any filter**:
   - Image → Filters → Pixel Art (or any other filter)
   - Adjust parameters if desired
   - Click "Apply Filter"

5. **Expected Results**:
   - ✅ Filter executes successfully (check logs)
   - ✅ Image **visually updates** on canvas immediately
   - ✅ Filtered result is displayed
   - ✅ Undo/redo works correctly
   - ✅ Multiple filters can be chained

6. **Check logs** for confirmation:
   ```
   Filter applied successfully, result: (1024, 1024)
   Updated active layer item with filtered image
   Filter applied and committed to history
   ```

### Regression Testing

**Legacy System** (no layers):
1. Create a canvas with NO layers (if possible)
2. Apply a filter
3. Verify it still works via legacy `self.item` path

**Edge Cases**:
1. Apply filter with no active layer selected
2. Apply filter when layer is deleted mid-operation
3. Apply filter with QImage conversion failure
4. Chain multiple filters rapidly

---

## Related Components

### Files Modified

**Core Fix**:
- `src/airunner/components/art/gui/widgets/canvas/mixins/canvas_scene_management_mixin.py`

**Tests Created**:
- `src/airunner/components/art/gui/widgets/canvas/mixins/tests/test_canvas_scene_management_mixin.py`
- `src/airunner/components/art/gui/widgets/canvas/mixins/tests/test_filter_display_integration.py`
- `src/airunner/components/art/gui/widgets/canvas/mixins/tests/__init__.py`

**Documentation**:
- `~/Projects/airunner/FILTER_DISPLAY_FIX.md`
- `~/Projects/airunner.wiki/Performance-Investigation.md` (this file)

**Previously Fixed** (database issues):
- `src/airunner/components/art/filters/pixel_art.py` - Type conversion
- `src/airunner/alembic/versions/449cbcdca2c4_update_bootstrap_data.py` - Migration bug
- `src/airunner/components/art/gui/widgets/canvas/custom_scene.py` - settings_key property
- `src/airunner/components/art/filters/tests/test_pixel_filter.py` - 17 unit tests
- `src/airunner/components/art/filters/tests/test_filter_utils.py` - 12 utility tests
- `src/airunner/components/art/filters/tests/test_filter_integration.py` - 5 integration tests

### Canvas Mixin Architecture

The canvas uses a sophisticated mixin-based architecture:

- `CanvasSceneManagementMixin` - Image placement and display (**FIX WAS HERE**)
- `CanvasLayerMixin` - Layer management (used by fix)
- `CanvasFilterMixin` - Filter application logic
- `CanvasDragDropMixin` - Drag and drop handling
- `CanvasItemManagementMixin` - Item creation/updates
- `CanvasHistoryMixin` - Undo/redo (reference for layer updates)
- `CanvasPersistenceMixin` - Database persistence
- `CanvasActiveImageMixin` - Image property management
- ~15+ other mixins for specific functionality

All mixins compose together in `CustomScene` class.

---

## Lessons Learned

### Architecture Insights

1. **Refactor Impact**: When adding a new system (layers), all code paths must be updated
2. **Testing Gaps**: Integration tests should verify entire pipelines, not just individual components
3. **Abstraction Leaks**: Property setters (like `current_active_image`) don't guarantee visual updates
4. **Mixin Complexity**: With 15+ mixins, it's easy to miss dependencies between systems

### Prevention Strategies

1. **Code Audits**: When refactoring major systems, audit all code paths
2. **Integration Tests**: Add tests that verify end-to-end workflows
3. **Documentation**: Document system architecture clearly (legacy vs new)
4. **Deprecation**: Consider deprecating legacy system once migration is complete
5. **Logging**: Enhanced logging critical for debugging complex mixin interactions

### Database vs Display Issues

This investigation revealed **TWO separate bugs**:

1. **Database Bug**: Corrupted filter parameters from buggy migration
   - Symptom: Wrong values in database
   - Fix: Fixed migration, reset values, added type conversion
   - Impact: Filter logic received correct parameters

2. **Display Bug**: Filter results not shown on canvas with layers
   - Symptom: Filter executes successfully but no visual change
   - Fix: Updated canvas update logic to support layer system
   - Impact: Visual updates now work with layers

**Important**: Fixing database values alone didn't solve the problem. Both bugs needed to be fixed.

---

## Future Considerations

### Potential Improvements

1. **Deprecate Legacy System**: Once confident in layer system, remove `self.item` path
2. **Unified Update API**: Create single method for updating canvas images (layer or legacy)
3. **Visual Update Signal**: Emit signal when canvas updates visually for external components
4. **Performance**: Cache layer item lookups to avoid repeated dictionary lookups
5. **Error Recovery**: Add fallback to re-create layer if it gets deleted unexpectedly

### Related Code That May Need Review

**Similar Issues Possible In**:
- Drawing/painting operations
- Image import/export
- Copy/paste functionality
- Transform operations (rotate, flip, resize)
- Any code that updates canvas images

**Recommended Audit**:
Search for all code that:
1. Sets `current_active_image` property
2. Calls `_load_image_from_object`
3. Directly updates `self.item`
4. May assume `self.item` exists

---

## References

### Key Code Locations

**Canvas Mixins**:
- `/src/airunner/components/art/gui/widgets/canvas/mixins/`

**Layer Management**:
- `canvas_layer_mixin.py` - Layer CRUD operations
- `canvas_history_mixin.py` - Undo/redo with layers (reference implementation)

**Filter System**:
- `canvas_filter_mixin.py` - Filter application
- `/src/airunner/components/art/filters/` - Filter implementations

**Scene Classes**:
- `custom_scene.py` - Main canvas scene
- `input_image_scene.py` - Input image handling

### Signal Flow

```
FilterWindow (UI)
  ↓ (user clicks "Apply")
build_filter_instance()
  ↓
filter_object.filter(image)  ← Filter logic executes here
  ↓
_load_image_from_object(filtered_image)
  ↓
_add_image_to_scene(image)
  ↓
_update_or_create_item(image)  ← FIX WAS HERE
  ↓
active_layer_item.updateImage(qimage)  ← Visual update
```

### Database Schema

**ImageFilter Table**:
- `id` - Primary key
- `name` - Filter name (e.g., "pixel_art")
- `enabled` - Whether filter is available
- Other metadata fields

**ImageFilterValue Table**:
- `id` - Primary key
- `image_filter_id` - Foreign key to ImageFilter
- `name` - Parameter name (e.g., "number_of_colors")
- `value` - Parameter value (stored as string)
- `default_value` - Default from bootstrap
- `data_type` - "int", "float", "string", etc.
- `min_value`, `max_value` - Range constraints

**Bootstrap Data**:
- Located in `src/airunner/components/art/data/bootstrap_data.py`
- Defines initial filter values
- Used by migrations and fix scripts

---

## Conclusion

This investigation uncovered and fixed two critical bugs:

1. **Database Corruption**: Fixed buggy migration and reset corrupted values
2. **Display Pipeline**: Updated canvas to work with new layer system

The fix ensures all filters work correctly with both the new layer-based architecture and legacy single-item system, maintaining full backward compatibility.

**Total Tests Added**: 41 tests (34 filter tests + 5 mixin tests + 2 integration tests)

**All Tests Passing**: ✅

**User-Facing Impact**: Filters now work as expected in all scenarios.

---

**Document Version**: 1.0  
**Last Updated**: 2025-01-XX  
**Author**: AI Runner Development Team
