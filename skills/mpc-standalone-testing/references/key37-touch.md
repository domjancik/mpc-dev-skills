# Touch gestures in native MPC skins

Observed on a Gen 1 Key 37 running MPC OS 3.10.1.12. The tests used a disposable pass-through VST2 insert with a native XYPad, a Mouse Down wrapper, and a separate Hold button. Probe parameters were excluded from automation and Q-Link mappings.

| Test | Observation |
| --- | --- |
| Plain XYPad | Physical touch and viewer drags delivered continuous X/Y and a start action. The values could remain at the last position after lift. |
| Separate Hold button | The viewer clicks tested produced no Hold parameter change. Physical Hold and multitouch remain unverified. |
| Native slider | The ordinary slider kept its value after lift. A slider using `ResetOnGestureEnd` returned to its default on lift, including on a viewer drag past its bounds. |
| Directly wrapped XY handles | The same modifier worked when applied directly to the X and Y parameter handles. Wrapping the relative alias in the probe lost X updates. |
| Physical block drag | The card followed the finger and dropped onto a valid seam on lift. In 13 recorded lifts from eligible seams, both axes reset within 1 ms. |

## Use a bounded drop region

With axes that default to zero, bind the XYPad handles directly, for example `ResetOnGestureEnd/Parameter 41` and `ResetOnGestureEnd/Parameter 42`. Treat a single zero as edge motion. In the tested probe, a pair of zeros within 12 ms marked a candidate end and used the last eligible preview target. A continuous drag along the left edge still delivered Y changes. The bottom-left corner can reach both default values while the finger is still down. Keep a margin around the drop area and cancel at that boundary. The timing window is an implementation heuristic for this firmware and probe.

Keep preview separate from mutation. At completion, check the target again and commit one edit only if the target remains valid. Cancel on screen changes, stale selection, or invalid placement. If the accepted drop area reaches the reset boundaries, fall back to explicit placement. A pause in coordinate updates cannot distinguish a stationary finger from lift.

Log timestamped parameter writes and the active target off the real-time callback. Repeat physical and viewer tests separately. Include a stationary hold, repeated taps at the same point, travel along the zero edge and corner, release outside the target, and tab change during a gesture.

## Touch and Q-Link on the same selector

In the tested property ruler, touch scrubbing and the Q-Link shared one continuous position. The editor derived the active property from the zone under the playhead. Quantizing the position on every update made the playhead jump. The working build let the playhead move within a zone and centered it only after an explicit discrete selection, such as choosing another block. Clamp the position before publishing any derived index.

The SDK lists widget actions and documents the gesture-end modifier in its [UI reference](https://github.com/inmusic-software/mpc-plugin-builder-sdk/blob/main/docs/ui-reference.md).
