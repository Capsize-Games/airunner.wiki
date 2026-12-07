# Image Filters

The headless service maintains image-filter metadata and routes filter actions over the internal signal bus for consumer applications (such as `airunnerweb`) to execute. There is no desktop canvas or `BaseFilter` rendering pipeline inside `services/src/airunner_services/`.

## Filter Metadata

Filter definitions are seeded from `services/src/airunner_services/bootstrap/imagefilter_bootstrap_data.py` into the `ImageFilter` and `ImageFilterValue` database models (`services/src/airunner_services/database/models/image_filter.py` and `image_filter_value.py`). When `AIRUNNER_ART_ENABLED` is false, the bootstrap dictionary is empty.

Seeded filters:

- **Pixel Art** (`PixelFilter`): `number_of_colors` (int, default `24`, range `2`–`1024`), `smoothing`, `base_size`
- **Gaussian Blur** (`GaussianBlur`): `radius`
- **Box Blur** (`BoxBlur`): `radius`
- **Film** (`FilmFilter`): `radius`, `red`, `green`, `blue`
- **Color Balance** (`ColorBalanceFilter`): `cyan_red`, `magenta_green`, `yellow_blue`
- **Halftone** (`HalftoneFilter`): `sample`, `scale`, `color_mode`
- **Registration Error** (`RegistrationErrorFilter`): per-channel X and Y offsets (`red_offset_*`, `green_offset_*`, `blue_offset_*`)
- **Unsharp Mask** (`UnsharpMask`): `radius`, `percent`, `threshold`
- **Saturation** (`SaturationFilter`): `factor`
- **Invert** (`Invert`): no parameters
- **RGB Noise** (`RGBNoiseFilter`): `red`, `green`, `blue`

## Filter Actions

`ImageFilterAPIServices` (`services/src/airunner_services/api/services/image_filter_services.py`) emits three signals carrying the `filter_object` payload:

- `CANVAS_APPLY_FILTER_SIGNAL`
- `CANVAS_PREVIEW_FILTER_SIGNAL`
- `CANVAS_CANCEL_FILTER_SIGNAL`

Consumer applications read the seeded filter metadata and execute the selected filter in their own renderer.

## See Also

- [Modules](Modules.md) - Service module overview
- [Image Generation](Stable-Diffusion.md) - Local and cloud art providers
