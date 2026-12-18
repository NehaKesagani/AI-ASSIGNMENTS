# AI-Based Travel Planner

## Overview
This project implements an AI-based travel planner that generates personalized travel itineraries based on user preferences, destination, travel duration, dietary requirements, and budget.

It recommends tourist attractions and food options, estimates travel expenses, and optimizes daily schedules according to user interests and available resources.

## Objectives
- Develop an intelligent travel planning system.
- Recommend tourist attractions based on user interests.
- Provide food recommendations based on dietary preferences.
- Estimate accommodation, food, transport, and attraction expenses.
- Generate personalized daily itineraries within a given budget.
- Optimize attraction selection based on preferences, visiting time, and cost.
- Integrate an optional live knowledge base using Wikidata.
- Validate the planner using test cases.

## Technologies Used
- Python
- JSON
- urllib
- itertools
- Google Colab
- Wikidata API (optional)

## Supported Destinations
The planner includes curated tourism information for:

- Hyderabad
- Mysuru
- Puducherry

## Features

### 1. Tourist Attraction Recommendation
Recommends attractions based on user interests such as:
- History
- Architecture
- Nature
- Wildlife
- Art
- Relaxation

Attractions are ranked according to interest matching, entry fees, and name.

### 2. Food Recommendation
Provides food suggestions according to dietary preferences:

- Vegan
- Vegetarian
- Any diet

### 3. Optional Beverage Pairing
Includes an optional beverage recommendation feature based on food categories, with non-alcoholic beverages as the default recommendation.

### 4. Cost Assessment
Estimates the total trip expenses, including:

- Accommodation
- Food
- Local transport
- Attraction entry fees

### 5. Personalized Itinerary Planning
Generates a multi-day travel schedule based on:
- Destination
- Number of days
- Budget
- Interests
- Dietary preferences

The planner selects attractions while respecting budget constraints and a maximum of six sightseeing hours per day.

### 6. Budget Optimization
Uses combinatorial search to evaluate possible attraction schedules and select an itinerary that maximizes interest score, attraction count, and lower attraction fees.

### 7. Wikidata Integration
Includes an optional live lookup feature using the Wikidata API to retrieve information about tourism entities.

## Implementation
The project consists of the following components:

1. Curated tourism knowledge base
2. Tourist attraction recommendation engine
3. Dietary-based food recommendation system
4. Optional beverage pairing module
5. Trip cost assessment function
6. Personalized itinerary and budget optimization algorithm
7. Plan display and customization utilities
8. Test cases and correctness verification

## Testing and Validation
The implementation includes test cases to verify:

- Attraction ranking based on interests
- Dietary restrictions in food recommendations
- Beverage pairing behavior
- Trip cost calculation
- Insufficient budget handling
- Successful itinerary generation
- Budget compliance
- Daily sightseeing hour limits
- Unique attraction selection
- Valid attraction selection for supported destinations

All offline correctness tests are included in the implementation.

## How to Run

### Google Colab
1. Open the notebook in Google Colab.
2. Run all cells sequentially.
3. Observe attraction recommendations, food suggestions, and budget estimates.
4. Generate a personalized itinerary.
5. Modify the destination, duration, budget, interests, and diet in the customization section.

### Local Python Environment
Run the Python script:

```bash
python ai_travel_planner.py
```

No external package installation is required for offline mode because the implementation uses Python standard libraries.

## Conclusion
This project demonstrates how AI techniques and combinatorial optimization can be applied to personalized travel planning. It combines preference-based recommendations, dietary filtering, budget assessment, itinerary generation, and optional knowledge base integration to create a customized travel experience.

---

**Domain:** Artificial Intelligence  
**Project:** AI-Based Travel Planner  
**Language:** Python

