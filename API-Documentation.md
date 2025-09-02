# OpenWeather API: One Call API 3.0
---
## Overview

One call API 3.0 is an in-depth compilations of weather data services from OpenWeatherMap that returns collective data at one call.


## Base URL
```yaml
   
    https://openweathermap.org/api/one-call-3
```

## Authentication

    Generate API keys from your OpenWeather Dashboard
    APPID = API Key
## Authorization
```http   The API keys are as query parameter for each call.
    https://openweathermap.org/api/one-call-3.0/onecall?appid={API Keys}
``` 

# Endpoints
   ### **Resources**
   There are five endpoints in the One Call 3.0 API weather data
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

    Http

    https://api.openweathermap.org/data/3.0/onecall?lat=33.44&lon=-94.04&appid={API key}
    

**Example Response**
~~~JSON               
{
   "lat":33.44,
   "lon":-94.04,
   "timezone":"America/Chicago",
   "timezone_offset":-18000,
   "current":{
      "dt":1684929490,
      "sunrise":1684926645,
      "sunset":1684977332,
      "temp":292.55,
      "feels_like":292.87,
      "pressure":1014,
      "humidity":89,
      "dew_point":290.69,
      "uvi":0.16,
      "clouds":53,
      "visibility":10000,
      "wind_speed":3.13,
      "wind_deg":93,
      "wind_gust":6.71,
      "weather":[
         {
            "id":803,
            "main":"Clouds",
            "description":"broken clouds",
            "icon":"04d"
         }
      ]
   },
~~~           
---


### 1. GET
**`> parameters`**



