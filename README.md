# Speech Emotion Recognition - Sound Classification

Complete Video Tutorial: https://youtu.be/-VQL8ynOdVg

## Project Description

This project focuses on Speech Emotion Recognition using sound classification. The goal is to classify audio recordings into different emotional states using deep learning techniques.

## Dataset Information

The Toronto Emotional Speech Set (TESS) dataset contains:
- **200 target words** spoken in the carrier phrase "Say the word _"
- **2 actresses** (aged 26 and 64 years)
- **7 emotions**: anger, disgust, fear, happiness, pleasant surprise, sadness, and neutral
- **2800 data points** (audio files) in total

The dataset is organized such that each actress and their emotions are contained within its own folder. Within each folder, all 200 target words audio files can be found. The format of the audio files is WAV.

## Output Attributes

- anger
- disgust
- fear
- happiness
- pleasant surprise
- sadness
- neutral

## Dataset Links

- **Primary Dataset**: https://www.kaggle.com/ejlok1/toronto-emotional-speech-set-tess
- **Additional Datasets**: https://www.kaggle.com/dmitrybabko/speech-emotion-recognition-en

## Libraries

- pandas
- matplotlib
- keras
- tensorflow
- librosa

## Neural Network

- **Architecture**: LSTM Network
- **Accuracy**: 67.00%

## Setup

1. Create and activate virtual environment:
   ```bash
   uv venv
   source .venv/bin/activate
   ```

2. Install required packages:
   ```bash
   uv pip install pandas matplotlib keras tensorflow librosa jupyter kagglehub
   ```

3. Run Jupyter notebook:
   ```bash
   jupyter notebook
   ```

## Usage

Open the notebook and run the cells to load and process the dataset.

