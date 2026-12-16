# Forge Vision

[Open the interactive demo](https://sivaji123256.github.io/forge-vision/)

Independent industrial inspection concept for a CVAT workflow. No affiliation with CVAT. Open index.html in Chrome or Edge. Everything runs in memory, without credentials or an external inference service.

## Two-minute walkthrough

1. Inspect the scratch on the gear. Toggle the label and scrub the sample sequence. The sample frames are variations of an AI-generated still.
2. Import a local clip for uniform sampling or use the built-in example. Review the illustrative coverage gaps.
3. Create synthetic variations. Inspect the draft boxes, correct labels, and freeze a session snapshot.
4. Run the model lab. Route failures back for human review, freeze another version and repeat.
5. Adjust project volume and review time. Print a customer proposal to PDF.

## Boundaries

The example dashboard, trend lines, coverage and historical model scores are scenario data. The browser benchmark is a small procedural classification experiment, separate from the project history. It cannot establish real-world performance. Synthetic overlays are for demonstration only. The ROI estimate is an editable scenario, not a vendor quote. No information is sent to CVAT. Reloading clears session data.

## Production integration plan

Use the CVAT Python SDK from a backend worker. Group frames by production lot and camera before splitting, reserve independent real lots for evaluation, and keep synthetic variants with their source in training. Record source hashes, sampling parameters, label schema, CVAT job IDs, annotation revision and model weights in a versioned manifest. Map reviewed regions back to original frame coordinates. Measure missed defects at a fixed false-reject budget by lot and defect type. Route uncertain development examples to a new CVAT task, preserving model predictions separately from adjudicated labels. Keep the locked test set out of that loop.
