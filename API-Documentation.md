# OpenWeather API: One Call API 3.0
---
# Overview

One call API 3.0 is an in-depth compilations of weather data services from OpenWeatherMap that returns collective data at one call.


# Base URL
https://openweathermap.org/api/one-call-3

# Authentication
Each call requires an API key to access the server. You can generate API keys from your OpenWeather Dashboard
APPID = API Key

# Endpoints
To make a call, the query parameter is along with the URL and the API key 

### **Resources**
* Current weather and forecasts
`https://openweathermap.org/api/one-call-3#current`

* Weather Data for any timestamp
`https://openweathermap.org/api/one-call-3#history`

* Daily Aggregation
``https://openweathermap.org/api/one-call-3#history_daily_aggregation``

* Weather Overview
`https://openweathermap.org/api/one-call-3#weather_overview`

* AI Weather Assistant
`https://openweathermap.org/api/one-call-3#ai_weather_assistant`
---
### Current Weather Data
**Example Request**

     https://api.openweathermap.org/data/2.5/weather?lat=44.34&lon=10.99&appid=[{API key}](https://home.openweathermap.org/api_keys)

**Example Response**
```JSON ```


---
# Method
### 1. GET
**`> parameters`**

# Rate Limit and Pricing

