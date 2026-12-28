# Synchronized but still wrong: why exposure-midpoint timestamps are non-negotiable for trainable ego data

Most of the embodied-data conversation fixes on a single number: the stereo exposure sync error σ, in microseconds. But sync is only half of alignment. You can lock the left and right cameras to the same exposure to within tens of microseconds and still ship data that silently breaks pose and action labels downstream — because the *semantics* of each frame's timestamp are wrong. Sync answers "are both views the same instant?"; timestamp semantics answers "which instant is that, exactly?" Get the second wrong and the first is wasted.

Timestamps are not just for sorting. In a training set, camera frames, IMU samples, and action labels are three timelines that must align to a single anchor, and the timestamp is that anchor. If the anchor's semantics are off, all three timelines shift together, and stereo disparity, pose estimation, and action timing drift with them.

Where does it go wrong? At least four places.

**One: exposure midpoint vs. readout end.** A rolling-shutter sensor exposes row by row; within one frame, the top rows and bottom rows capture genuinely different instants, nearly a full frame period apart. If the scene is moving, the top and bottom halves of the same frame record two different moments in the world. Tagging the frame at "readout complete" stamps a systematically late time on the whole frame and leaves intra-frame row skew unresolved. The fix is to stamp the frame at its **exposure midpoint** — the middle of the exposure interval — and record that convention with the data. A global shutter exposes the whole array at once and has no intra-frame skew, but its timestamp convention still has to be pinned down, not assumed.

**Two: one clock domain, no after-the-fact software alignment.** Give the two cameras, the IMU, and the timestamp counter each their own crystal and "line them up" in software afterwards, and you have the subtlest trap in long captures: the three clocks drift independently, invisible in a short clip, but over tens of minutes the accumulated drift cannot be re-aligned after the fact. The correct architecture shares a single clock source — hardware FSYNC/DRDY pins lock exposure and sampling to the same clock, and the timestamp counter travels with the raw archive.

**Three: a 64-bit nanosecond counter that never wraps.** A 32-bit counter in nanoseconds wraps within tens of seconds; the moment it wraps, the timeline jumps and alignment breaks. A monotonic 64-bit ns counter, preserved per frame in the archive, keeps an entire session traceable.

**Four: the camera–IMU fixed offset td, measured per device.** There is a fixed bias between IMU sampling and camera exposure; leave it unmeasured and you default it to zero, so pose and vision differ by a constant forever. Trainable-grade data measures td per device and ships it with the package; evaluation-grade data re-checks its drift per session.

None of these four is a hardware-deficiency problem; all of them are archive-semantics problems. A watchable set (L0) never cares — video decodes and plays, good enough. But to reach a training set (L2), timestamp semantics is a first-principles gate. A large share of the hours labeled "training-grade" in this industry stall exactly here: the sync error was measured, but nobody asked what the timestamps mean.

How do you check? Ask three questions: Is the frame stamped at exposure midpoint or at readout end? Do the two cameras and the IMU share one clock domain with a 64-bit ns counter? Is the camera–IMU offset td measured per device and delivered? If the answer to any of these is unclear, the hours stay "watchable" no matter how many there are.

The competition in data standards is moving from "how much did you record" to "are your timestamps semantically correct." Upgrading the timestamp from "sortable" to "trainable" is the step the industry has to take on its way from quantity anxiety to quality delivery.

*JUST DATA archives and retains 161,000+ hours of multi-view ego data under exactly these conventions: exposure-midpoint timestamps, a single clock domain, a 64-bit ns counter, and per-device td — all standing training-grade delivery requirements.*
