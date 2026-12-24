# Touch swipe

Optional `override-layer`, `override-left-keycode`, and `override-right-keycode`
properties select alternate keycodes while the specified layer ID is active.
The layer is checked when the swipe threshold is reached. The same touch state
is retained across layer changes, so changing layers cannot retrigger a swipe
until the finger is lifted. The default `override-layer = -1` disables this feature.

Run swipe detection after orientation correction and before scroll scaling.
One instance must serve one input listener. The normal Zephyr input thread
serializes callbacks. There is no delayed work or shared gesture state.
TOUCH down resets only on the idle-to-touch transition. Every TOUCH up fully
resets touching, fired, both signed accumulators and total vertical travel.
HWHEEL accumulates signed horizontal motion; WHEEL accumulates signed vertical
motion and absolute vertical travel. Using total vertical travel prevents
repeated up/down scrolling from cancelling the dominance guard.
Detection requires abs(horizontal) >= threshold AND
abs(horizontal) >= total_vertical_travel * axis-ratio. After firing, no further
samples are accumulated until all fingers release, including duplicate down
events and reversals. Integer arithmetic saturates safely at int32 limits and
uses int64 for magnitude and ratio calculations.

HWHEEL always returns ZMK_INPUT_PROC_STOP, even outside touch. WHEEL, TOUCH,
cursor and button events pass unchanged.
