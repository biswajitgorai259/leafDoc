# 🌱 LeafDoc: Smart Agriculture – Plant Disease Detection Using Leaf Image Processing

## 📌 Project Overview

LeafDoc detects plant diseases from a single leaf photograph using Digital Image Processing and Machine Learning. The system finds the leaf edge, places a numbered pin on every infected spot, estimates how much of the leaf is affected, and suggests actions.

The main aim of this project is to show how image processing and machine learning can support smart agriculture by helping farmers identify plant diseases early, from a phone or laptop, without installing an app.

## 🎯 Project Objectives

- To load and preprocess leaf images (resize, noise removal, contrast enhancement).
- To separate the leaf from the background with HSV colour seed and GrabCut segmentation.
- To pinpoint each infected spot (dark, brown and yellow spots) with its own numbered pin.
- To separate small spots from whole-leaf yellowing (chlorosis).
- To extract colour, shape and texture features (28 features).
- To classify the disease using a Random Forest model, with a colour-rule fallback.
- To reject photos that do not show a leaf.
- To report affected area, health score, severity and recommended actions.

## 🗂️ Dataset Information

The project does not include image data. To train the classifier, use a public dataset:

- **PlantVillage dataset** (Kaggle): leaf images of several crops and diseases, one folder per class.

Put the data in `data/PlantVillage/`, with one folder per class. The `data/` folder is not uploaded to GitHub.

## ⚙️ Project Methodology

The project follows these major steps:

1. **Image Loading:** Decode the uploaded photo and fix its rotation.
2. **Image Preprocessing:** Resize to 512 px, apply Gaussian blur, and optional CLAHE contrast boost.
3. **Leaf Verification and Segmentation:** Check that the image shows a plant leaf, then separate the leaf with HSV seed and GrabCut.
4. **Lesion Pinpointing:** Find dark, brown and yellow spots inside the leaf edge, and give each spot its own pin.
5. **Feature Extraction:** Compute 28 colour, shape and GLCM texture features.
6. **Classification and Severity:** Predict the disease with Random Forest (or colour rules), and grade severity as Low, Medium or High.

## 🧠 Machine Learning Algorithms

- **Random Forest Classifier** (300 trees, balanced class weights), trained with `train/train_classifier.py`.
- **Colour rules** (prototype), used when no trained model file is present.

An optional CNN (ONNX) path is included, but it has not been tested yet.

## 📊 Project Results

**Image-processing stage (synthetic leaves with known ground truth):**

| Measure | Result |
| --- | --- |
| Leaf segmentation IoU | 98.6% |
| Lesion pixel precision | 100% |
| Lesion pixel recall | 89% |
| Spot pin precision | 100% |
| Spot pin recall | 100% |

**Classification accuracy:** not measured yet. Run `train/train_classifier.py` on PlantVillage to get the test accuracy and the per-class report.

These results come from synthetic test images. They are not a measure of field accuracy.

## 🛠️ Technologies and Libraries Used

- Python
- Flask (web server)
- OpenCV (image processing)
- NumPy
- scikit-learn (Random Forest)
- scikit-image (GLCM texture)
- Joblib
- Matplotlib
- Pillow
- HTML, CSS and JavaScript (front end)

## 📂 Folder Structure

```
leaf-disease-detector/
├── app.py                    # Flask server (port 5005) and API routes
├── requirements.txt          # Python libraries
├── README.md
├── templates/
│   └── index.html            # Web page
├── static/
│   ├── css/style.css         # Liquid glass UI, desktop and mobile layout
│   ├── js/app.js             # Upload, pins, table, CSV, report, history
│   └── img/                  # White sketch background (wide and tall)
├── src/
│   ├── preprocess.py         # Decode (EXIF fix), resize, noise removal, CLAHE
│   ├── segment.py            # Leaf verification, GrabCut, lesion pinpointing
│   ├── features.py           # Colour, shape and texture (GLCM) features
│   ├── pipeline.py           # Runs all steps together, spots and health score
│   ├── classify.py           # Random Forest / CNN (ONNX) / colour-rule advice
│   ├── sample.py             # Synthetic image for "Try sample leaf"
│   └── __init__.py
├── train/
│   ├── train_classifier.py   # Random Forest training, accuracy, confusion matrix
│   ├── make_demo_data.py     # Synthetic data, for testing only
│   └── evaluate_pipeline.py  # Image-processing accuracy on synthetic leaves
├── data/                     # PlantVillage dataset goes here (not on GitHub)
├── models/                   # Trained model is saved here
└── samples/                  # Sample images
```

## 📁 Project Files

- `app.py` – Flask server and API routes (port 5005).
- `src/segment.py` – leaf verification, GrabCut segmentation and lesion pinpointing.
- `src/pipeline.py` – runs all steps together and builds the result.
- `src/features.py` – 28 colour, shape and texture features.
- `src/classify.py` – Random Forest, CNN (ONNX) and colour-rule classification with advice.
- `templates/index.html`, `static/` – liquid glass web interface.
- `train/train_classifier.py` – trains the Random Forest model.
- `train/evaluate_pipeline.py` – measures the image-processing stage on synthetic leaves.
- `requirements.txt` – Python libraries.

## ▶️ How to Run the Project

**On your laptop:**

1. Install Python 3.10 or newer.
2. Create a virtual environment and install the libraries:
   ```
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # Mac / Linux
   pip install -r requirements.txt
   ```
3. Start the server:
   ```
   python app.py
   ```
4. Open `http://localhost:5005` in your browser.
5. Upload a leaf photo, or click **Try sample leaf**.

**To train a model (optional):**

```
python train/train_classifier.py --data data/PlantVillage --per-class 300
```

## 🔮 Future Scope

- Improve segmentation for more accurate disease-region detection.
- Train and test the classifier on PlantVillage and real field photographs.
- Add a fine-tuned CNN through the ONNX hook.
- Support several leaves in one image.
- Add advice in local languages for farmers.

## 📝 Conclusion

This project demonstrates how Digital Image Processing and Machine Learning can support smart agriculture. By combining colour segmentation, leaf verification, lesion pinpointing and a Random Forest classifier, the system shows each infected spot, estimates the affected area and suggests actions. It is an academic demonstration of how technology can support early plant disease detection. Its classification accuracy on real photographs still needs to be measured.

---

**Project Category:** Image Processing
**Project Title:** Smart Agriculture – Plant Disease Detection Using Leaf Image Processing