# SkillScout - AI-Powered Career Guidance

SkillScout is a web application that uses artificial intelligence to analyze your skills, interests, and experience to recommend the best career opportunities for you.

## Features

- **AI-Powered Analysis**: Advanced algorithms analyze your profile to provide personalized career recommendations.
- **Skill Tracking**: Track your skills development and get recommendations for improvement.
- **Career Insights**: Get detailed insights about different career paths and required skills.

## Project Structure

```
SkillScout/
├── app.py                  # Main application file
├── requirements.txt        # Python dependencies
├── README.md               # Project documentation
├── data/                   # Data files for model training
│   └── processed/          # Processed data files
├── instance/               # Instance-specific files
│   └── skillscout.db       # SQLite database
├── scripts/                # Scripts for data processing and model training
│   ├── data_collection/    # Data collection and generation scripts
│   │   ├── data_collection.py
│   │   └── generate_synthetic_data.py
│   ├── model_training/     # Model training scripts
│   │   └── train_model.py
│   ├── prediction/         # Prediction scripts
│   │   └── predict_careers.py
│   └── run_pipeline.py     # Pipeline orchestration script
├── src/                    # Source code (reorganized)
│   ├── models/             # Model-related code
│   ├── utils/              # Utility functions
│   ├── templates/          # HTML templates
│   └── static/             # Static files
│       └── images/         # Image files
└── templates/              # HTML templates (legacy)
```

## Installation

1. Clone the repository
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Run the application:
   ```
   python app.py
   ```

## Usage

1. Register a new account or log in
2. Complete your profile with your skills, experience, and interests
3. View personalized career recommendations
4. Explore detailed insights about each recommended career

## Technologies Used

- Flask: Web framework
- SQLAlchemy: Database ORM
- Flask-Login: User authentication
- Bootstrap: Frontend styling
- Scikit-learn: Machine learning for career predictions

## License

This project is licensed under the MIT License - see the LICENSE file for details. 