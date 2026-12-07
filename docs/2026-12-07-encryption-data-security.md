# Encryption Isn't a Switch — It's a Chain: The Engineering View of Ego Data Security

Many people treat "data security" as a switch: encrypted means safe, unencrypted means unsafe. For embodied Ego data, that framing is wrong in a specific way — it mistakes confidentiality for the whole of security.

The threats to Ego data sit in four places: a device being lost or stolen, traffic crossing an untrusted network, a server being breached, and an insider accessing more than they should. Encryption addresses only part of this. It guarantees "stolen data can't be read," but it does nothing about "authorized people reading the wrong thing." Real security is a chain — device, transport, storage, access — and it only holds if all four links close.

**On-device: ciphertext at rest.** A head-mounted recorder operates in real work environments where the device itself can be lost. Raw data should be encrypted the moment it lands on storage, paired with on-device de-identification before anything leaves the device, so a lost unit yields no readable footage.

**In transit: end-to-end encryption, no plaintext relay.** Crowdsourced capture devices often sit on public Wi-Fi; uploading plaintext is the equivalent of going unclothed. An encrypted channel (e.g., TLS) must span the whole path from device to server, with intermediate nodes forwarding only ciphertext. Any plaintext landing anywhere along the path is a hole.

**At rest: separate keys from data.** Encrypted archives — raw packs, training copies, evaluation ground truth — should be stored in isolated tiers as ciphertext, with keys held separately and physically apart from the data. Otherwise encryption is theater: a key stored next to its lock is no lock at all.

**Access: least privilege plus audit.** Who can read what, which segments, and for what purpose must be logged. Evaluation sets above all need an isolated environment with read-only sealing.

The most underrated part of the chain is key lifecycle. Generation, distribution, rotation, and revocation are each an engineering problem — "we use encryption" doesn't cover it. A key that never rotates, or isn't revoked in time, is a key with no expiry date.

One more thing people miss: encryption has a cost. For a pipeline of 161,000+ hours of near-lossless video, encryption can't be a post-processing step tacked on at the end — it has to be a default stage inside the capture pipeline, or throughput collapses. Security has to be the default, not an option.

For the most isolated scenarios, the ultimate fallback is private deployment: data and tooling both live inside the customer's own facility, shrinking the security boundary to something physically manageable. In the EGO-S2 four-tier framework, this is the delivery mode for training and evaluation sets.

In one line: encryption keeps data from being stolen, permissions and auditing keep it from being misused, and private deployment keeps it from leaving. Together they form a trust chain a customer can audit — and only that earns the data a place in a training pipeline.
