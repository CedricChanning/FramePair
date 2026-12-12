# FramePair 0.3.6.1

- Auto Ratio Correction can now adjust width and height by up to 1% each, with no 8-pixel cap. For example, a 3496 × 1966 photo can be cropped to 3488 × 1962 for an exact 16:9 ratio.
- FramePair now prefers the crop that keeps the most of your photo. It repeats edge pixels only when no crop fits within the limit.
- Fixed a rounding issue that could slightly distort corrected thumbnails.
