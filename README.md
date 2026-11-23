# Flag Atlas — Flag Recognition

A MobileNetV2 image classification project for recognizing clean country and territory flag drawings. Built with PyTorch and trained in Google Colab.

**[Open Flag Atlas](https://flags-atlas.netlify.app)** — upload a clean flag image or try a sample. The interface supports **Uzbek, English and Korean**, and remembers your language choice.

The app is hosted on Netlify. Predictions run in your browser using the exported ONNX model; uploaded images are not sent to a server. Colab does not need to stay open, and using the app does not retrain the model.

## Results

- 252 country/territory labels merged into **248 visual classes**.
- 25,200 synthetic images: 20,160 training, 2,520 validation, 2,520 test.
- 10 training epochs on CPU (approximately 7 hours).
- Best validation accuracy: **100%**, first reached at epoch 8.
- Synthetic test accuracy: **100%**.

These scores measure synthetic variants of the same original flag drawings used to create the training data. They do **not** establish accuracy on independent flag designs or real photographs.

Manual checks correctly recognized Uzbekistan and other tested flags. An external Indonesia drawing was confused with Monaco; a fabric flag photo also failed. These are documented limitations, not part of the reported synthetic test score.

## Known limitations

- Designed for clean, flat flag illustrations; fabric, folds, shadows, backgrounds and unusual crops can cause errors.
- Similar flags can be confused, including Monaco and Indonesia.
- Training, validation and test images are synthetic variants of the same source drawings. The reported 100% is a synthetic test result, not measured real-world accuracy.
- The model always scores the known classes. It is not trained to reliably reject images that are not flags; an uncertainty message is not an unknown-image detector.
- Softmax percentages are model scores, not calibrated probabilities or accuracy guarantees.
- Identical flag designs are grouped, so the model cannot distinguish the territories within those groups.

## Run in Google Colab

1. Upload `flags_training.zip` to the root of Google Drive (`MyDrive`).
2. Open [the notebook](notebooks/Flag_Recognition_Colab.ipynb) in Google Colab.
3. Select a GPU runtime when available; CPU also works but is slower.
4. Run cells in order, authorize Drive access, and train the model.
5. Run the final test, then upload a clean flag image for prediction.

Outputs are saved to `MyDrive/flag_model/`: `best_flag_model.pth`, `classes.json`, `history.json`, and `test_report.csv`. Training does not automatically resume after a lost session. Prediction can load the saved checkpoint without retraining.

## Model and data

The model starts with ImageNet pretrained MobileNetV2 weights. Its classifier is replaced with 248 outputs. The first 3 epochs train the classifier, then all layers are fine-tuned for 7 epochs using AdamW and cross-entropy loss. The checkpoint is selected using validation accuracy; the test set is evaluated afterwards.

Original drawings: [Flagpedia](https://flagpedia.net/download) / [FlagCDN](https://flagcdn.com/). Flagpedia describes its flag images as public domain in its [terms](https://flagpedia.net/terms).

Each original produces 80 training, 10 validation and 10 test variants at 224×224. Variations include scale, placement, light backgrounds, mild brightness, blur and JPEG compression. No flips, rotations or hue changes are applied.

Identical drawings are grouped: FR/MF, BV/NO/SJ, and UM/US. Some labels represent territories rather than sovereign countries. Similar flags can remain ambiguous, particularly when margins or aspect ratios differ from training examples.

## Repository contents

- `notebooks/Flag_Recognition_Colab.ipynb`: training, evaluation and image upload prediction.
- `results/training_log.txt`: recorded training and test output.
- `web/`: three-language browser app, ONNX model, runtime and sample images.

The training dataset archive and original PyTorch `.pth` checkpoint are not included in this repository; they remain in the project owner's Google Drive. The exported ONNX model is included in `web/assets/flags.onnx`.

## Browser app

The `web/` directory contains the actual trained model exported to ONNX and a browser-only UI. User images stay on the device.

Use the [deployed app](https://flags-atlas.netlify.app), or run locally from this repository:

```bash
python3 -m http.server 8765 --directory web
```

Then open [localhost:8765](http://localhost:8765).

Serve over HTTP(S), not file://, because WebAssembly and model loading use fetch. Three sample flags are included. Uploaded images are resized with their aspect ratio preserved. Similar flags and out-of-domain inputs remain limitations.

ONNX Runtime Web 1.22.0 is distributed under its MIT license; see `web/assets/ONNX-RUNTIME-LICENSE`.

The language selector updates interface text and country names without rerunning prediction.

## Deployment

The current Netlify site was deployed manually from the contents of `web/` (with `index.html` at the deployment root). To update it, upload the updated `web/` folder or a ZIP of its contents to the existing Netlify project. A GitHub push alone does not update this manual deployment.
