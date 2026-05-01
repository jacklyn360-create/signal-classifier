# 🎵 Signal Classifier

A deep learning model that classifies audio signals into three categories: **Sine waves**, **Square waves**, and **Noise**.

## 📊 Project Overview

This project implements a **Convolutional Neural Network (CNN)** trained on synthetic signals to classify 1-second audio samples (8kHz sample rate) into one of three signal types:

- **Sine Wave**: Smooth, continuous oscillation
- **Square Wave**: Sharp corners, abrupt transitions
- **Noise**: Random signal without pattern

## ✅ Model Performance

- **Test Accuracy**: ~99-100%
- **Architecture**: 1D CNN with Conv1d layers
- **Input**: 1-second audio signals (8000 samples at 8kHz)
- **Output**: Classification with confidence scores

## 📁 Files

- `signal_classifier.ipyd.ipynb` - Main Jupyter notebook with training and testing
- `signal_classifier.pth` - Trained model weights
- `requirements.txt` - Python dependencies
- `.gitignore` - Git ignore patterns

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/signal-classifier.git
cd signal-classifier
```

### 2. Create a virtual environment
```bash
python -m venv venv
venv\Scripts\activate  # On Windows
source venv/bin/activate  # On macOS/Linux
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Open the notebook
```bash
jupyter notebook signal_classifier.ipyd.ipynb
```

## 📖 Usage

### Test Synthetic Signals
```python
# Test a sine wave at 5 Hz
create_and_test_custom_signal("sine", 5.0)

# Test a square wave at 4 Hz
create_and_test_custom_signal("square", 4.0)

# Test noise
create_and_test_custom_signal("noise")
```

### Test Your Own Audio Files
```python
# Modify the 'your_files' list with your audio file paths
test_audio_file("path/to/your/audio.wav")
```

## 🔬 Model Architecture

```
Input (1 channel, 8000 samples)
↓
Conv1d(1, 16, kernel_size=64, stride=8)
↓
ReLU
↓
AdaptiveAvgPool1d(32)
↓
Flatten
↓
Linear(16*32, 64)
↓
ReLU
↓
Linear(64, 3)
↓
Output (3 classes: Sine, Square, Noise)
```

## 📊 Signal Characteristics

At any frequency (e.g., 6 Hz):

| Signal | Shape | Pattern | Values |
|--------|-------|---------|--------|
| **Sine** | Smooth curve | Regular oscillation | -1 to +1 (smooth) |
| **Square** | Sharp corners | Hard transitions | Only ±1 |
| **Noise** | Random scatter | No pattern | Random -1 to +1 |

## 🛠️ Training

The model was trained on 1500 synthetic signals:
- 500 sine waves (1-10 Hz)
- 500 square waves (1-10 Hz)
- 500 noise signals
- 80% train / 20% test split
- 10 epochs with Adam optimizer

## 📝 Notebook Cells

1. **Import libraries** - Load PyTorch, librosa, matplotlib
2. **Generate signals** - Create sine, square, and noise functions
3. **Create dataset** - Generate 1500 training samples
4. **Build model** - Define SignalClassifier CNN
5. **Train model** - Train for 10 epochs
6. **Test model** - Evaluate on test set
7. **Visualize** - Plot predictions
8. **Save model** - Export weights to .pth
9. **Load model** - Reload and test
10. **Interactive testing** - Test custom signals
11. **Audio testing** - Test real audio files
12. **Comparison** - Visualize differences between signal types

## 🎯 Example Output

```
🎛️ Testing Sine 5Hz
Signal: Sine 5Hz
Predicted: Sine (confidence: 0.99)
```

## 🔧 Requirements

- Python 3.8+
- PyTorch 2.0+
- NumPy
- Matplotlib
- Librosa
- SoundFile
- Jupyter

See `requirements.txt` for full list.

## 📜 License

MIT License - feel free to use this project for learning and experimentation.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements!

## 📧 Contact

For questions or suggestions, open an issue on GitHub.

---

**Happy signal classifying! 🎵**
