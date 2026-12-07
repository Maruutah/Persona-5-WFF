# Persona 5 Theme V2: standalone Wear OS watch face

This project recreates a Facer watch face as a standalone Watch Face Format
(WFF) app. Install the APK on the watch; it does not import into Facer.
The XML targets WFF 2 (Wear OS 5 / API 34 or later).

## What is translated

`app/src/main/res/raw/watchface.xml` is based on the 66 decoded source layer IDs,
using the images in `drawable-nodpi` and fonts in `font`. It includes the
day/night background switch, date, time, time-of-day text, weather icons,
watch battery, heart rate, outdoor temperature in Fahrenheit, steps, and a simplified ambient mode.

Active backgrounds use the supplied higher-quality portrait PNG artwork.
Both 768x1365 originals are cropped to the same square source rectangle
(x=0, y=350, width=768, height=768), then proportionally downsampled to
480x480 PNGs: `p5_day_background` and `p5_night_background`.
They fill the 320x320 design canvas without stretching; the circular watch
clips the corners. When weather data is available, `WEATHER.IS_DAY` selects
the daytime artwork using the weather provider's local daylight status.
If weather is unavailable, daytime falls back to 05:00-18:59, with night
otherwise. Available cached weather remains in use even if an update fails;
switching accuracy depends on the provider's location and refresh timing.
Both backgrounds remain hidden in ambient mode. Time-of-day text labels
keep their separate hour-based schedule.

Active date and weekday lettering now use pre-sized calendar
artwork (see below). The font-calibration details that follow describe the
original text conversion, retained for the digital clock and ambient date.

The date, clock, and time-of-day text use baseline rotation pivots derived from
the bundled fonts' ascent/descent metrics. Decorative rectangles rotate around
their source top-left anchors, rather than the WFF default center. These
mappings were checked against the original Facer inspector; image resources,
font sizes, and layer order are preserved.
Text backdrops remain separate source layers with their own positions, sizes,
rotations, and original stroke widths; they are not outlines on the foreground
white text.
Small renderer calibration offsets lift the month by 4 design pixels and move
it right by 2, lift the day, weekday, hour, seconds, and colons by 1, and enlarge
both minute layers by 2%. These adjustments preserve the separate backdrop
layers, source font sizes, expressions, and ambient visibility.

The white date, clock, and time-of-day characters also have separate black
support layers at their exact foreground geometry, with a 2-design-pixel
outline. These merge into the original offset backdrops so exposed white tips
stay inside the combined black silhouette, without shrinking or clipping the
foreground. Support layers use the same live text and conditions and disappear
in ambient mode. This is an intentional rendering correction, not an additional
layer from the Facer source; the decorative outer white date strokes are unchanged.
Foreground/support sizing is calibrated per group against an equal-scale,
identical-digit Facer preview, rather than uniformly resized.
Current foreground scales are month 0.94128804, day 0.95089302,
hour/minutes 0.97010298, and seconds/time-of-day 0.960498: proportional reductions
of 2%, then two successive 1% reductions, from the preceding per-group
calibration. The hour foreground's earlier 4-design-pixel right adjustment is
retained; the complete hour foreground/support and backing groups are then
shifted 3 design pixels left together to open the gap beside the first colon.
Vertical positions retain the user's preferred lower placement inside the
backdrops, rather than following the whole-image white-mask registration.
The original offset backdrops retain their separate geometry.
White hour/minute fonts are now 70/69 design pixels (down from 73/72), with
matching support outlines, to sit more comfortably inside those backdrops.
Hour foreground/support text is centered inside spacious boxes, with a shared
per-hour offset measured from Yikes 70 advance widths to preserve right alignment.
This keeps the final digit's overhang away from the clipping boundary without
relying on trailing whitespace, which the watch renderer ignores.
Their enclosing group's rotation/scale anchor stays at its original location.
The black hour backing uses the same centered-box technique with Yikes 77
advance widths, preserving its original anchor, tilt, size, and 10-pixel outline
while allowing the outline to extend beyond the final digit's advance.
Both white clock colons use matching 54-pixel text, 355-degree tilt, and vertical
placement, with their matching support outlines.
The hour-to-minute colon, support outline, and offset black backing are shifted
3 design pixels right together to balance the gap between the digits.
Battery labels and decorative date layers are not part of these adjustments.
Active month, day, and weekday artwork use separate bottom, middle, and top
layers in the upstream draw order. The solid middle layer fixes the faded
weekday text caused by using the partially transparent top image alone.
Date images are pre-sized to 23% of their original canvas, alpha-cropped, and
positioned using their shared source coordinates; the month/weekday and day
have separate horizontal offsets to fit around the existing weather icon.
All three month layers, including the underline, are shifted 14 design pixels
left together and rotated 5 degrees clockwise around the month area to increase
separation from the day number.
All three weekday layers are shifted 8 design pixels left together to leave
more space beside the temperature.
All 31 days, 12 months, and 7 weekdays are selected through WFF conditions.
Months use the upstream alternate placement for two-digit days.
The existing white date and weekday text remains in ambient mode; all calendar
images disappear there. Active weekday labels are fixed English artwork;
ambient weekday text continues to use the device's locale.

Time-of-day labels use the original calibrated Yikes text and black backings,
not the calendar sprites. Hour boundaries remain Night 00:00-04:59,
Morning 05:00-11:59, Noon 12:00-12:59, Afternoon 13:00-17:59, and
Evening 18:00-23:59. These labels are hidden in ambient.
The digital hours, minutes, seconds, and all lower
readouts retain their preceding geometry and data sources.
Weather uses the repo's normal-color three-frame PNG sequences, cropped using
shared frame bounds and pre-sized to 44x44, displayed at 50x50 with the center
shifted 4 design pixels left. WFF 2 `SequenceImages` loops at 3 fps
while visible in active mode; weather artwork is hidden in ambient. Continuous
animation can increase battery use. No external API or runtime resizing service
from the Rainmeter skin is included.
Conditions map to sun (clear/sunny), cloud (cloudy/partly cloudy/fog/mist/windy),
rain (all rain/thunderstorms), and snow (all snow/sleet). These are the repo's
four artwork families, so fog, wind, and thunder have approximate rather than
distinct symbols. Unavailable or unknown conditions show `?`.
The heart is rendered at approximately 30.039x28.391 to match the edited
choice-panel reference.
The pink watch glyph is replaced by a matching pink battery symbol; the number
still reports the watch battery. The second white colon's earlier 4-pixel
left adjustment is retained. Its foreground, support, and backing are moved
another 3 design pixels left together; all seconds layers move 6 design pixels
left, bringing the seconds 3 pixels closer to that colon.
The status area uses the supplied transparent `p5choice.png` artwork
(`p5_status_choice`) behind three rows. Its reference Facer center is (92,267),
size 160.874x124.829, rotation 344 degrees. Fractional position transforms
and image scale factors preserve these dimensions and center despite WFF's
integer base bounds. It is drawn before all status contents.
Steps occupy the upper black strip: white Yikes foreground with
a separate red (#F03A3A), 4-pixel outline backing, rotated about -27 degrees.
Both step text layers share identical bounds, rotation, and scale, centered
on the fixed baseline anchor (101,236) near the footprint. Counts grow in
both directions rather than leaving a large gap when the count is short.
Heart rate occupies the white middle strip: cyan size 19 Yikes with a separate
black 5-pixel outline backing, rotated -19 degrees, baseline center (124,263),
and heart center (91,268).
Battery occupies the bottom black strip: white Yikes with a separate
pink 3-pixel outline backing, unrotated. A pink 19x19 battery symbol replaces
the reference watch icon at center approximately (106,293).
Step and battery text use size 18 rather than Facer's 17 to compensate for
the watch renderer's smaller visible glyphs; horizontal scales are 1.1 and
0.95 respectively.
Heart-rate and battery foreground/backing pairs also share identical centered
bounds and rotations, anchored at (124,262) and (133,298) respectively.
Both text pairs are lowered 2 pixels within their strips; the entire status
section, including the background and all icons, is lowered 4 pixels from
the reference layout to separate it from the clock. Footprints and their red
backing are enlarged 60% around their existing fractional centers, retaining
the -33-degree rotation; slight overlap beyond the strip is intentional.
The missing-HR placeholder receives the
same backing and placement as a live reading. All status artwork is hidden
in ambient; the existing clock, calendar, weather, and scenery are preserved.

Calendar artwork credit: BHDown, via
[Mive82/Persona-5-Calendar](https://github.com/Mive82/Persona-5-Calendar),
revision `2c31c897301914821aefc8eb0acb7e5399cc5943`,
normal-color `Assets/Day/0`, `Assets/Month/0`, `Assets/Week/0`, and
`Assets/ToD/0`, plus `Assets/Weather/icons0/0` through `icons2/0`.
The repository declares WTFPL licensing and credits
BHDown's recreated calendar graphics. Retain these credits and verify upstream
artwork rights before redistributing; the repository license does not establish
rights to Atlus's underlying designs.

Battery text uses the same font-metric baseline mapping as the clock, including
baseline rotation pivots. This lifts both battery labels by 6 design pixels
relative to the earlier center-anchored conversion; their source baselines are
237 (watch) and 243 (the former phone label).

Outdoor temperature overlaps the weather icon's lower-right edge, using black
Yikes lettering on a white text-shaped outline like the weekday, not a box.
It uses the same built-in WFF weather source as the weather
artwork, with no added companion app or polling service. Temperature is always
shown in Fahrenheit, converting Celsius data when necessary, rounded to whole
degrees. The smaller size accommodates the unit suffix. Missing weather or an
unrecognized unit displays `--`; an available reading with a refresh error
remains visible with a small `!` beside the reading. The temperature label
is hidden in ambient mode.

The former cyan phone-battery area now displays heart rate in beats per minute
using WFF's `HEART_RATE` sensor source, rounded to an integer. A missing or
nonpositive reading displays `--`, not a fabricated pulse. The supplied Persona
heart image has a transparent background and retains its red, black, and green
colors. The icon and reading are hidden in ambient mode. Heart-rate availability
and sampling are controlled by Wear OS; this face adds no custom sensor service.
The pink battery symbol and percentage continue to report the watch battery.

The step count retains expanded center-aligned bounds for longer counts.
Its compact footprint and red backing follow the upper choice strip,
rotated -33 degrees.

This is a best-effort recreation, not a pixel-perfect conversion:

- The original gives no round image for layers 2, 64, and 65, so they cannot
  be rendered. Layers disabled in both source states remain disabled.
- WFF and Facer use different weather categories. Icons are mapped
  approximately; there is no direct category for the scattered-cloud layer.
  A `?` indicates unavailable, unknown, or windy weather. Weather may require
  location data on the watch.
- WFF 2 does not provide the original Facer phone-battery field. Its area has
  intentionally been repurposed for heart rate.
- Text bounding boxes, alignment, colors, shape geometry, effects, and ambient
  mode are approximations. The source uses color `0` for some dark text; this
  draft treats it as opaque black. Review the appearance on a device.
- Step count and weather availability depend on the watch and its settings.

`source/facer_layers.json` is the decoded original; `watchface.json` is its
Base64-encoded source. The existing `source/translation_report.json` is a
historical report from an earlier draft and does not describe the current XML.

## Build and test

Build the `app` debug APK with Android Studio, then install it on a compatible
watch or emulator and choose the watch face from the device's watch-face picker.
Test all seven weekday selections and the ambient weekday, daytime and nighttime backgrounds, weather availability, Fahrenheit
temperature (including negative and three-digit readings), heart-rate availability, step count,
and ambient mode; visual accuracy and device behavior are not guaranteed by
schema validation alone.

Original artwork by SurvivingArch. For personal use; do not redistribute assets
without permission.
