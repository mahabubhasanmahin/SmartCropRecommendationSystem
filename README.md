# Smart Crop Recommendation System

A machine learning web app that recommends the best crop based on soil nutrients and environmental conditions.

## Features

- Predicts suitable crop using ML
- Uses Nitrogen, Phosphorus, Potassium, temperature, humidity, pH, and rainfall
- Flask web interface
- Includes sample crop recommendation dataset
- GitHub-ready project structure

## Project Structure

```text
SmartCropRecommendationSystem/
├── app.py
├── train_model.py
├── requirements.txt
├── README.md
├── .gitignore
├── data/
│   └── Crop_recommendation.csv
├── models/
│   └── .gitkeep
├── templates/
│   └── index.html
└── static/
    └── style.css
```

## Installation

```bash
pip install -r requirements.txt
```

## Train the Model

```bash
python train_model.py
```

## Run the App

```bash
python app.py
```

Open in browser:

```text
http://127.0.0.1:5000
```

## GitHub Upload Commands

```bash
git init
git add .
git commit -m "Initial commit - Smart Crop Recommendation System"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` with your GitHub username and repository name.

## Tech Stack

- Python
- Flask
- Pandas
- Scikit-learn
- NumPy
- HTML/CSS


## Upload to Your GitHub Repository

Repository URL:

```text
https://github.com/mahabubhasanmahin/SmartCropRecommendationSystem
```

Commands:

```bash
git init
git add .
git commit -m "Initial commit - Smart Crop Recommendation System"
git branch -M main
git remote add origin https://github.com/mahabubhasanmahin/SmartCropRecommendationSystem.git
git push -u origin main
```

If `remote origin already exists` error shows:

```bash
git remote set-url origin https://github.com/mahabubhasanmahin/SmartCropRecommendationSystem.git
git push -u origin main
```
