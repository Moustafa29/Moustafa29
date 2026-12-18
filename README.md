# Moustafa Ahmed

AI Engineer in Alexandria, Egypt, working in computer vision, NLP and deep learning, with a background in applied data science and statistical modelling.
B.Sc. Computing and Data Science, Alexandria University, 2025.

### [receipt-extraction](https://github.com/Moustafa29/receipt-extraction)

Structured field extraction from photographed receipts with LayoutLMv3 on CORD — **73.0 micro F1** on real OCR input.

- Only **64%** of CORD's annotated fields survive a realistic OCR pipeline.
- A baseline trained the standard way, on annotation boxes, scores **93.0 F1** on annotation input and **23.8** on real OCR input — same checkpoint.

### [bilingual-rag-eval](https://github.com/Moustafa29/bilingual-rag-eval)

Arabic–English RAG evaluation over a 33,476-chunk parallel corpus — measuring how much of the language gap is retrieval and how much is generation.

- Retrieval costs both languages the same **0.117** of absolute accuracy, despite Arabic recall@5 being 8 points lower.
- A saturated benchmark reports a **zero** language gap where a realistic corpus leaves **+0.078** — a ceiling artefact, not a result.
- 195 tests, including automated checks that every figure in the README matches its results file.

### [Brain-Computer Interface for Smart Home Control](https://github.com/Moustafa29/Brain-Computer-Interface-for-Smart-Home-Control)

Hands-free control of a door, window and fan from a single-channel EEG headset, built for people with severe motor impairments. Paper under review at IJIES.

- A fuzzy-gated double-blink rule drives the door and window: two first-time users completed **96.4%** of 472 cued commands in live sessions, with no false activations at rest.
- CNN-BiLSTM blink classifier at **88.4%** accuracy on recording sessions it never saw in training (session-grouped cross-validation, 36 sessions).
- ESP32 controller for the servos and fan, with a keypad lock and gas and flame alarms; a safety interlock blocks every command while a flame is detected (**21/21** refused in a logged test).
- Flutter app in progress.

### [Sales Forecasting and Demand Prediction](https://github.com/Moustafa29/Sales-forecasting-and-demand-prediction)

Weekly sales forecasting across 45 Walmart stores — XGBoost at **$84K MAE**, plus a stacked-ensemble meta-model for demand classification at **97% accuracy**. Feature engineering over seasonality, holidays, lagged sales and economic indicators; deployed as a Streamlit app in Docker.

**Stack:** Python · SQL · C++ · PyTorch · TensorFlow · Hugging Face Transformers · YOLOv8 · OpenCV · ONNX · TensorRT · FAISS · scikit-learn · XGBoost · pandas · NumPy · Docker · Streamlit · Git · Linux
