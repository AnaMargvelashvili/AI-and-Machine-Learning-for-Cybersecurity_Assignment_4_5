# Assignment 4 & Assignment 5
Network Traffic Classification using Deep Learning

## Course
AI and Machine Learning for Cybersecurity

---

## Assignment 4 – Implementation

### Dataset
For this assignment, the dataset  
`Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`  
was used.

The dataset contains network traffic features extracted from PCAP files
and includes labeled normal and DDoS attack traffic.

---

### Preprocessing
- The CSV dataset was loaded using the pandas library
- Irrelevant and non-numeric columns were removed
- Missing and invalid values were handled
- Class labels were encoded
- Numerical features were normalized

---

### CSV to Image Conversion
To apply deep learning techniques, the network traffic data was transformed
into grayscale image representations:

- Each network flow was reshaped into a **9×9 grayscale image**
- Each image represents the behavior of one traffic flow
- This step enables the use of a Convolutional Neural Network (CNN)

---

### Model
A **Convolutional Neural Network (CNN)** was trained using TensorFlow/Keras.

The model architecture includes:
- Convolutional layers
- Batch normalization
- Dropout layers
- Fully connected layers

The trained model was saved as:
```
cnn_ddos_detector.keras
```

---

### Training and Evaluation
The model was trained on the processed dataset and evaluated using:
- Accuracy
- Classification report
- Confusion matrix

The trained model achieved high accuracy (approximately **99%**) in detecting
DDoS attacks.

---

## Assignment 5 – Documentation

This section documents the implementation of Assignment 4.

### How the Code Works
1. The CSV dataset is loaded and preprocessed
2. Network traffic flows are converted into image representations
3. A CNN model is trained on the generated images
4. The trained model is evaluated using standard classification metrics
5. Grad-CAM is used to visualize important regions influencing predictions

---

### How to Run the Project
1. Upload the following files to Google Colab:
   - `AI ML Assignment 4.py`
   - `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`

2. Run the following command:
   ```bash
   python "AI ML Assignment 4.py"
   ```

---

### Libraries Used
- Python 3
- pandas
- numpy
- scikit-learn
- tensorflow / keras
- matplotlib

---

## Final Status
- Assignment 4: **Completed**
- Assignment 5: **Completed**
