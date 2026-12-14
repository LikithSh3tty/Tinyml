# TinyML Lab

Lab work for Tiny Machine Learning (MAI524B-5), MSc Artificial Intelligence and Machine Learning, CHRIST (Deemed to be University).

**Likith Shetty, 2548551**

The labs take small models from raw data to full INT8 TensorFlow Lite files that fit on a microcontroller. They cover motion sensing, keyword spotting and person detection. Every notebook is saved with its outputs, so the results can be read without running anything.

## Labs

| Notebook | Topic | Data | INT8 result |
|---|---|---|---|
| [Lab 1 & 2](2548551_Lab1%262.ipynb) | Payload slide detection from a gyroscope | Own phyphox recording | 3.27 KB (float model: 87.6% accuracy) |
| [Lab 3](2548551_Lab3.ipynb) | Human activity recognition, four quantization schemes compared | Own phyphox recordings | 8.09 KB, 81 of 81 test windows |
| [Lab 4](2548551_Lab4.ipynb) | Quantization-aware training against post-training quantization | CIFAR-10 subset | QAT 76.3%, PTQ 71.9%, about 610 KB |
| [Lab 5](2548551_Lab5.ipynb) | Keyword spotting with a depthwise separable CNN | Mini Speech Commands | 53.66 KB, 99.25% |
| [Lab 6](2548551_Lab6.ipynb) | Streaming keyword spotting and live tests | Lab 5 model, microphone | 75% close, 65% at 1 m, 55% in noise |
| [Lab 7](2548551_Lab7.ipynb) | Visual wake words with MobileNetV2 transfer learning | COCO val2017 | 626.6 KB, 76.2% |
| [Lab 8](2548551_Lab8.ipynb) | Keyword spotting for ESP32 (training and export) | Speech Commands v0.02 | 37.7 KB, 94.99% |
| [Lab 9](2548551_Lab9.ipynb) | Visual wake words for ESP32 (training and packaging) | COCO val2017 | 20.6 KiB, 67.2% |

The full write-up is in the [lab manual](2548551_TinyML_LabManual_Final.docx). The manual lists the activity recognition lab as Lab 02, while the notebook file is named Lab3.

GitHub cannot preview the Lab 7 notebook because of its size. Open it in [nbviewer](https://nbviewer.org/github/LikithSh3tty/Tinyml/blob/main/2548551_Lab7.ipynb) instead.

## Running the notebooks

The notebooks were written for Google Colab. Open one there and run the cells from top to bottom.

- **Labs 1 to 3** need phyphox recordings, which are not in this repository. Lab 1 & 2 expects `phyphox_gyro_data.csv`. Lab 3 expects `idle.csv`, `walking.csv` and `situps.csv`.
- **Labs 4, 5, 7, 8 and 9** download their own datasets.
- **Lab 6** needs three files saved by Lab 5: `kws_int8.tflite`, `kws_config.json` and `kws_bench_clips.npz`.

## Known limits

- Lab 1's friction estimate is not usable, because the signal had already settled at the chosen slide time.
- Lab 6 and Lab 7 phone tests are incomplete and are not counted as results.
- Labs 8 and 9 prepare files for the ESP32. Speed, memory use and accuracy on the board were not measured.
- Latency figures come from a computer and do not represent a microcontroller.

## Tools

Python, TensorFlow and Keras, TensorFlow Lite, TensorFlow Model Optimization, scikit-learn, OpenCV, phyphox, Arduino IDE for the ESP32 sketch.
