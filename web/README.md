# Flag Atlas

Static browser application using the trained MobileNetV2 checkpoint exported to ONNX. All inference runs locally with ONNX Runtime Web 1.22.0 (MIT).

Live app: https://flags-atlas.netlify.app

Languages: Uzbek, English and Korean, with the selected language saved on the device.

From the repository root, serve over HTTP: `python3 -m http.server 8765 --directory web`, then open http://localhost:8765.

Input: PNG/JPEG/WEBP, max 10 MB. White composite, aspect-preserving fit inside 200x200, centered 224x224 canvas; ImageNet normalization. Output: 248 logits, softmax, top 3 classes. Low scores/margins show an uncertainty message, not a validated unknown-image detector.

Best checkpoint: epoch 8. Synthetic validation/test 100%; not an independent-source benchmark. Known limitations: Monaco/Indonesia ambiguity and real fabric photographs. Original flags: https://flagpedia.net/download (provider marks flag drawings public domain).

Conversion checked with ONNX checker; PyTorch/ONNX maximum random-input logit difference <0.00002. Browser inference and uploaded Uzbekistan screenshot verified locally.
