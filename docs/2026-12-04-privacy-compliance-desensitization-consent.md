# Desensitization Isn't Blurring, In-Country Storage Isn't Optional: Three Hard Compliance Gates for Embodied Data

Ego video for embodied-AI training differs from public datasets in one fundamental way: it captures not "content" but "a person's field of view." A head-worn stereo rig records everything the wearer sees — colleagues' faces, customers' license plates, proprietary processes on the shop floor, live system screens. Once that footage enters a training pipeline, privacy and compliance are not a post-hoc blur applied at the end; they are the precondition for the data being usable at all.

In the EGO-S2 four-tier scheme, privacy and consent are a distinct set of hard requirements (H1) that tighten with each tier rather than acting as an on/off switch:

- Viewable (L0): verbal notice to the collector; internal browsing only.
- Material (L1): written authorization plus site authorization; still restricted to internal R&D.
- Training (L2): desensitization across faces, license plates, and on-screen text before the data may enter training.
- Evaluation (L3): additional third-party portrait-rights and trade-secret screening, with auditable records.

The progression is deliberate: the closer data gets to training and release, the higher the compliance cost — and the step cannot be skipped.

Take desensitization first. It is far from "put a blur on the face." The critical frames in embodied training are hands and motion; the desensitization algorithm must remove identifiable information without corrupting hand keypoints or polluting action semantics. A desensitization that smears the whole frame effectively downgrades a training set to waste footage — behind it sits a full engineering chain of detection, tracking, and inpainting, not a filter.

Then consent. The distinctive risk of ego data is the unforeseen third party: the operator has signed, but the coworker or customer walking through the frame has not. Authorization therefore has to be layered — collector notice, operator written consent, and site authorization all required by the material tier, with third-party portrait screening appended at the evaluation tier.

Finally, in-country storage (H3). All four tiers require storage and use within the country, and even publishing evaluation results demands separate approval. This is not a commercial preference but a data-sovereignty baseline: for data tightly coupled to a nation's manufacturing capability, in-country storage means auditability, accountability, and control.

The real difficulty is not any single step but provability. "We desensitized it" is a claim with no weight; the ability to produce per-session desensitization reports, trace every collector's authorization, and pass third-party audit is what licenses data into a legitimate training pipeline. Scale can be bought with hardware; a compliance chain that survives audit can only be built with process discipline. That is the final — and non-negotiable — step between "viewable footage" and a "trainable asset."
