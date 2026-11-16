# at³: an automated size distribution calculator for TEM-based nanoparticle scans

Developed a full-stack Django web application to automate Transmission Electron Microscopy (TEM) scan characterization, progressing from an NFQ Level 7 capstone using traditional computer vision to an NFQ Level 8 final year project featuring deep learning.

- Engineered the core Django Model-View-Template (MVT) architecture, relational MySQL schemas for projects/analyses, and Tesseract OCR automation to parse scaling factors from image legends.
- Implemented dual-pipeline image processing comparing traditional Circle Hough Transforms (CHT) via OpenCV against custom Convolutional Neural Networks (CNNs) in TensorFlow/Keras.
- Utilized NumPy, Pandas, and Matplotlib/Seaborn for statistical size distribution calculations and data visualization.