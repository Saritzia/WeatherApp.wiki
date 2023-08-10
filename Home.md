Welcome to the WeatherApp wiki!

## App Design
<img width="1269" alt="image" src="https://github.com/Saritzia/WeatherApp/assets/117513515/046a7100-58fe-463d-84a7-ac93c673482d">

## Views
SplashView: Start view.
HomeView: A tab bar view.
CurrentView : Show the weather at the current moment.
ForecastView : Show the forecast for the next 4 days.
DetailView: A detail view of the selected day.

```mermaid
---
title: Main Secuence Diagram 
---

sequenceDiagram

    participant SPLASH as SplashView
    participant HOME as HomeView
    participant DETAIL as DetailView
    participant CURRENT CurrentView
    participant FORECAST as ForecastView

    SPLASH->>HOME: Users tap the start button.
    HOME->>CURRENT: Users search the weather by location or city name.
    HOME->>FORECAST: Users search the weather by location or city name.
    FORECAST-->>DETAIL: 

```