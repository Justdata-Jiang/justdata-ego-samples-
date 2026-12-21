# From 500K to 5M Hours: In the Midst of Quantity Anxiety, What's Actually Scarce Is "Trainable Hours"

In March 2026, JD.com announced it would build the world's largest embodied-intelligence data collection center, targeting 5 million hours of real-world human video in year one and 10 million in year two (China News Service; Shenzhen News). Around the same time, on-the-ground reporting pegged the industry's existing stock of high-quality real data at roughly 500,000 hours — enough, at 2,000–5,000 hours per deliverable-grade skill, to support only a few dozen skills against the tens of thousands needed for commercial deployment: a gap of roughly four orders of magnitude.

That four-order-of-magnitude gap has pushed the industry into quantity anxiety. But pinning everything on hours misses the deeper problem: not every hour can enter the training pipeline. Between "captured" and "trainable" sits a whole stack of geometry, timestamping, QA, and annotation gates. How much of any 5-million-hour pile is genuinely trainable depends on whether the capture side got these things right.

We grade ego data into four tiers by usability:

- Viewable (L0): both streams decode and play back; calibration, exposure sync, IMU and metadata can all be relaxed. Fine for scene survey, demo, coarse screening — unusable for any training.
- Source (L1): dual video plus per-device intrinsics/extrinsics, timestamps, IMU and a complete raw archive, sync at a basic threshold, but no systematic QA or labels. Can be re-processed or upgraded; cannot be trained on directly.
- Trainable (L2): sync, per-device calibration, near-lossless bitrate, per-frame metadata, QA gates, and full 2D/3D hand and action labels all in place — only then is it fit for pretraining / mid-training / post-training.
- Evaluation (L3): on top of L2, metric depth ground truth, confidence masks, reproducible eval scripts, fixed splits and downstream evidence — physically isolated from training data.

The tiers are cumulative: each contains all requirements of the one below. Much of the industry's "hours" today sits at L0/L1, not L2.

Why is "trainable" hard? Climbing from L0 to L2 costs real yield and money at every step: stereo exposure sync must go from "roughly aligned" to σ < 100 µs with a histogram; intrinsics/extrinsics must be calibrated per device and re-checked per session rather than shared per model; bitrate must be near-lossless with no B-frame timestamp reordering; every frame needs a 64-bit nanosecond timestamp and exposure parameters; depth needs a failure-region mask with no inpainting; faces, plates and screens must be redacted. Get any one wrong, and the hours come back rejected at the training gate — viewable, but unusable.

So the question to ask a supplier is not "how many hours do you have" but "which tier do your hours sit in, and what's your trainable ratio." Hours are the denominator; trainable hours are the numerator. Stacking hours without tiering just replaces "data scarcity" with "data pile." In the middle of quantity anxiety, the four-tier scheme is the ruler that turns "more" into "usable."
