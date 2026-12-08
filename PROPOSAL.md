# AI Calories Tracker

## Team Members
- Amina Bibi - 010
- Malaika Naeem - 041
- Ayesha Ahsan - 044

## Project Idea
AI Calories Tracker is an AI-powered application designed to help users understand the nutritional content of their daily meals. Users can upload pictures of their food, and the agent will analyze the images to identify the food items and estimate their calories, proteins, carbohydrates, and fats. The application will also save meal records and generate a daily nutrition summary. It will provide useful nutritional information to help users make informed food choices. All nutrition values will be estimates and may vary depending on food ingredients and portion sizes.
## Problem Statement
People do not know how many calories they eat in a day. They eat unhealthy food without knowing its calories. This causes health problems like weight gain and weakness.

## Proposed Solution
Our tracker will use AI to analyze food images and give:
- Name of the food
- Total Calories
- Proteins, Carbs and Fats
- Health Score out of 10
- Daily Calories Summary
## Agent Design


Our AI Calories Tracker will work as an intelligent agent that receives food images, analyzes them, makes decisions, and provides nutritional information to users.

1. Perceive (Input)

- The user uploads a picture of their meal.
- The agent receives the food image.
- The image is prepared for AI analysis.

2. Decide (Processing)

- The AI model analyzes the image and identifies the food items.
- The agent estimates the food portion size.
- It estimates calories, proteins, carbohydrates, and fats.
- If the food or portion size is unclear, the agent asks the user for confirmation.

3. Act (Output)

- The agent displays the identified food name and estimated nutritional values.
- It saves the meal record.
- It updates the user's daily nutrition summary.
## Agent Workflow Diagram
```mermaid
flowchart TD
    A([Start]) --> B["User uploads food image"]
    B --> C["Perceive: Receive image"]
    C --> D["Decide: Identify food"]
    D --> E["Estimate portion size"]
    E --> F["Estimate nutrition"]
    F --> G{"Information clear?"}
    G -->|No| H["Ask user for confirmation"]
    H --> D
    G -->|Yes| I["Act: Display nutrition"]
    I --> J["Save meal record"]
    J --> K["Update daily summary"]
    K --> L([End])
```


All nutritional values will be estimates and may vary according to ingredients and portion sizes.
## Tools and Technologies
- Python
- Pillow
- Pandas
- OpenRouter API
- GitHub

## Expected Outcome
Our AI Calories Tracker will provide an easy-to-use application that helps users identify food items and estimate their nutritional values. It will maintain daily meal records and generate nutrition summaries. The application will help users understand their food intake and make informed food choices.
