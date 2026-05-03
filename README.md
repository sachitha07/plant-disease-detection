# Plant Leaf Disease Detection Project

This plant leaf disease detection project was developed using Python, Flask, TensorFlow, and NumPy. The model was trained over 3000+ datasets of plant leaf images, and it can now accurately identify 10+ different types of plant diseases. The project is deployed as a web application, where users can upload images of plant leaves, and the model will predict the type of disease.

## Technologies Used

- TensorFlow: An open-source machine learning framework used for training and building the deep learning model.
- NumPy: A powerful library for numerical computing in Python, used for efficient array operations and data manipulation.
- Flask: A micro web framework used for deploying the plant leaf disease detection model as a web application.
- Python: The primary programming language used for building the model and the web application.

![Images of the web app](Leaf%20Disease%20Prediction.png)

## 🚀 How to Use

### 🔹 Run Locally

1. Clone the repository:

   ```
   git clone https://github.com/sachitha07/plant-disease-detection.git
   cd plant-disease-detection
   ```

2. Install required dependencies:

   ```
   pip install flask tensorflow numpy pillow h5py
   ```

3. Run the application:

   ```
   python leaf.py
   ```

4. Open your browser and go to:

   ```
   http://127.0.0.1:8080
   ```

5. Upload a plant leaf image to get disease prediction results.



### 🐳 Run Using Docker

1. Pull the Docker image:

   ```
   docker pull sachitha07/plant-disease-app:latest
   ```

2. Run the container:

   ```
   docker run -d -p 8080:8080 sachitha07/plant-disease-app:latest
   ```

3. Open your browser:

   ```
   http://localhost:8080
   ```

4. Upload an image and view predictions.



### ⚠️ Notes

* Make sure Docker Desktop is running before using Docker commands.
* The model is pre-trained, so no training is required.


## Dataset

The model was trained using a dataset of 3000+ images of plant leaves, annotated with different types of plant diseases. The dataset was used to train the deep learning model to accurately classify and detect plant leaf diseases.

## Contributions

Contributions to the Plant Leaf Disease Detection Project are welcome! If you find any issues or want to add new features, feel free to submit bug reports, feature requests, or pull requests to help improve the project.

## Contact

For any inquiries or questions, please contact [saqlainrashed2001@gmail.com](mailto:your-email-address). We would love to hear your feedback and suggestions!
