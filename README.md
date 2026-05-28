# Bioacoustic Monitoring System using CNN 🧠

## Description
This project is a deep learning-based classification system built using PyTorch. It uses a ResNet18 model for image-based classification as a prototype for bioacoustic monitoring concepts.

## Note
This implementation currently uses image datasets as a demonstration of classification techniques. It can be extended to audio-based bioacoustic signal analysis.

## Tech Stack
- Python
- PyTorch
- Torchvision
- Deep Learning (CNN - ResNet18)

## Model Architecture
- Pretrained ResNet18
- Modified final layer for custom classification
- CrossEntropyLoss
- Adam Optimizer

## Training Process
- Data augmentation using transforms
- Training on labeled dataset
- Validation accuracy tracking
- Model saved as `.pth` file

## Output
- Trained model: bioacoustics_cnn.pth
- Classification performance based on validation accuracy

## Future Improvements
- Convert to real audio-based bioacoustic detection
- Use spectrogram processing
- Deploy as edge AI system for forest monitoring
