# Mental Health Signal — Student Wellness Analytics

![Wellness Dashboard Mockup](assets/images/dashboard.png)

This project is an AI-powered student wellness forecast tool that predicts a mental health score based on various factors such as daily habits, social media platform usage, screen time, and stress levels.

## Architecture

![AI Prediction Workflow](assets/images/workflow.png)

The project consists of:
*   **Frontend**: A premium dashboard experience built with HTML, CSS (`style.css`), and JavaScript (`script.js`). The UI collects student data such as age, gender, country, academic level, social media usage patterns, study/sleep hours, and stress levels.
*   **Backend**: A FastAPI backend (`main.py`) that serves a `/predict` endpoint. It receives student data, processes it, and queries a pre-trained Machine Learning model (`Mental_Health_Model.pkl`).
*   **Machine Learning Model**: A serialized scikit-learn model that predicts a mental health score (0-10) based on the provided inputs.

## Setup & Running

1. **Prerequisites**: Make sure you have Python installed. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. **Run Backend**: Start the FastAPI backend server:
   ```bash
   uvicorn main:app --reload
   ```
3. **Run Frontend**: Open `index.html` in a web browser to view the wellness dashboard and interact with the prediction model.

## Data Points

The model expects the following input data:
*   **Demographics**: Age, Gender, Country, Academic Level
*   **Platform Usage**: Most Used Platform, Purpose of Use, Avg Daily Usage Hours, Daily Unlocks
*   **Habits**: Study Hours, Physical Activity Hours, Sleep Hours Per Night
*   **Stress**: Self-reported Stress Level
