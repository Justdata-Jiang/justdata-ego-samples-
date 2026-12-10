# Pre-Token Standardization: Between the Material Set and the Training Set, the Gap Is Not Hours — It Is Format

The industry is competing on hours these days: leading players are announcing collection targets in the millions-of-hours range. But hours do not equal trainability. Whether a batch of data can go straight into a training pipeline depends less on how long the video is than on whether its format was unified before tokenization — which is exactly the problem Pre-Token standardization solves.

## The problem is not the video, it is the format

Multi-view ego data is inherently heterogeneous: different rigs, different views, different resolutions and sampling rates, and annotation naming written by different teams. In a corpus of 160,000+ hours (161,200h), six-camera rigs account for roughly 30%, with the rest split across single- and dual-camera combinations; scenarios span eight categories — factory, hotel, home, retail, logistics, agriculture, food service, and others. If those differences survive all the way to training, they corrupt the post-tokenization structure and force the model to spend capacity on variation that carries no signal. The cost of per-batch re-cleaning also grows linearly with volume.

## In the four-tier system, format is the watershed

Against the EGO-S2 four-tier scheme, the essence of Pre-Token standardization is moving the jump from "material set (L1)" to "training set (L2)" upstream, to the source. The watchable and material tiers may tolerate H.264, container timestamps, and plain directories; the training and evaluation tiers demand a different regime — a single MCAP archive source, a 64-bit nanosecond timestamp, a unified coordinate system (camera frame: x right, y down, z forward), fixed-schema JSON, and a traceable SDK and data dictionary. None of these requirements makes the footage look better. They all point at one thing: ensuring data arrives downstream already in the same structure.

## Three layers of alignment, done before the token

Pre-Token standardization operates at three layers. First, temporal alignment: building on microsecond-level time synchronization, every frame's hardware timestamp is fixed to a 64-bit nanosecond counter under a single clock domain (mapping to F4). Second, structural and metadata alignment: video and structured signals such as joint angles and force readings are consolidated into fixed-schema JSON, delivered alongside the video. Third, annotation alignment: actions, object boundaries, and success/failure labels land on consistent naming and coordinate conventions (mapping to F5's coordinate convention and F1's archive container).

## Conclusion

The payoff of Pre-Token standardization is reusability: capture once, sell many times, so different customers receive the same schema and plug into their training pipelines without a second cleaning pass. After tokenization the input structure is stable, and the model stops paying for format noise. Turning "trainable" from a vague adjective into a verifiable engineering specification — that is the foundation on which data becomes an asset.
