# Edge Detection with OpenCV

This repository contains implementations of edge detection algorithms using OpenCV and Python.

## 📋 Contents

- **Sobel Edge Detector** - Implementation of the Sobel operator for edge detection
- **Prewitt Edge Detector** - Implementation of the Prewitt operator for edge detection

## 🔧 Requirements

- Python 3.x
- OpenCV (cv2)
- NumPy
- Matplotlib

## 📦 Installation

1. Clone this repository:
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv .venv
.venv\Scripts\activate  # On Windows
```

3. Install required packages:
```bash
pip install -r requirements.txt
```

## 🚀 Usage

### Sobel Edge Detector

The Sobel operator uses two 3×3 kernels to compute gradient approximations for horizontal and vertical changes in image intensity.

Open and run `Sobel_Edge_Detector.ipynb` in Jupyter Notebook or VS Code.

**Features:**
- Detects edges in both X and Y directions
- Combines both gradients for comprehensive edge detection
- Visualizes original image, Sobel X, Sobel Y, and combined results

### Prewitt Edge Detector

The Prewitt operator is similar to Sobel but uses slightly different kernels for edge detection.

Open and run `Prewit_Edge_Detector.ipynb` in Jupyter Notebook or VS Code.

**Features:**
- Custom Prewitt kernels for X and Y directions
- Combines both gradients for complete edge detection
- Visualizes original image, Prewitt X, Prewitt Y, and combined results

## 📊 How It Works

Both edge detectors work by:
1. Converting the input image to grayscale
2. Applying convolution with specific kernels to detect gradients
3. Computing absolute values of the gradients
4. Combining X and Y gradients for final edge detection

## 📁 Project Structure

```
.
├── Sobel_Edge_Detector.ipynb    # Sobel implementation
├── Prewit_Edge_Detector.ipynb   # Prewitt implementation
├── image.jpeg                    # Sample input image
├── requirements.txt              # Python dependencies
└── README.md                     # This file
```

## 🖼️ Input Image

Make sure to have an `image.jpeg` file in the root directory, or modify the image path in the notebooks to point to your desired image.

## 📝 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements!

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.
