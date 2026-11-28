# Image Filters

The headless service maintains image-filter metadata and routes filter actions over the signal bus for consumers (for example, airunnerweb) to execute. There is no Qt canvas in this package; the retired desktop filter widget, canvas, and the `airunner.filters` / `BaseFilter.filter()` Python API are gone.

## Filter Metadata

Filter definitions are seeded in `services/src/airunner_services/bootstrap/imagefilter_bootstrap_data.py` and persisted in the `ImageFilter` / `ImageFilterValue` database tables (`services/src/airunner_services/database/models/image_filter.py`, `image_filter_value.py`). When `AIRUNNER_ART_ENABLED` is not set, the bootstrap data is empty.

Available filters:

- **Pixel Art** (`PixelFilter`) - `number_of_colors` (int, 2-1024), `smoothing`, `base_size`
- **Gaussian Blur** (`GaussianBlur`) - `radius`
- **Box Blur** (`BoxBlur`) - `radius`
- **Film** (`FilmFilter`) - `radius`, `red`, `green`, `blue`
- **Color Balance** (`ColorBalanceFilter`) - `cyan_red`, `magenta_green`, `yellow_blue`
- **Halftone** (`HalftoneFilter`) - `sample`, `scale`, `color_mode`
- **Registration Error** (`RegistrationErrorFilter`) - per-channel offsets
- **Unsharp Mask** (`UnsharpMask`) - `radius`, `percent`, `threshold`
- **Saturation** (`SaturationFilter`) - `factor`
- **Invert** (`Invert`) - no parameters
- **RGB Noise** (`RGBNoiseFilter`) - `red`, `green`, `blue`

## Filter Actions

`ImageFilterAPIServices` (`services/src/airunner_services/api/services/image_filter_services.py`) emits these signals with a `filter_object` payload:

- `CANVAS_APPLY_FILTER_SIGNAL`
- `CANVAS_PREVIEW_FILTER_SIGNAL`
- `CANVAS_CANCEL_FILTER_SIGNAL`

Consumers that need image filtering should read the bootstrap metadata and execute the named filter in their own renderer; the headless service only seeds metadata and emits the signals.

Removed: `Dither` is no longer in the bootstrap data, and subclassing `BaseFilter` with `apply_filter` no longer applies — that package does not exist in `services/src/`.
