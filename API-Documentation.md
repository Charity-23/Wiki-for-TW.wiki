# OpenWeatherMap: One Call API 3.0
---
## Overview

One call API 3.0 is an in-depth compilations of weather data services from OpenWeatherMap that returns collective data at one call.


## Base URL
```yaml
   
    https://openweathermap.org/api/one-call-3
```

## Authentication
The API Key is sent to your confirmation after sign-up. You can always generate API key in your account.

    APPID = API Key
## Authorization
Each call requires an API key passed along as query parameter.
```http   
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
### GET current weather data

**Example Request**

Getting current data by `lat` and `lon`

```http
https://api.openweathermap.org/data/3.0/onecall?lat=33.44&lon=-94.04&appid={API key}
```   

**Example Response** `200 OK`

`JSON`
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
### GET weather for timestamp

**Example Request**
```http
https://api.openweathermap.org/data/3.0/onecall/timemachine?lat=39.099724&lon=-94.578331&dt=1643803200&appid={API key}
```
Example Respone `200 OK`

`JSON`
```JSON                
  {
  "lat": 52.2297,
  "lon": 21.0122,
  "timezone": "Europe/Warsaw",
  "timezone_offset": 3600,
  "data": [
    {
      "dt": 1645888976,
      "sunrise": 1645853361,
      "sunset": 1645891727,
      "temp": 279.13,
      "feels_like": 276.44,
      "pressure": 1029,
      "humidity": 64,
      "dew_point": 272.88,
      "uvi": 0.06,
      "clouds": 0,
      "visibility": 10000,
      "wind_speed": 3.6,
      "wind_deg": 340,
      "weather": [
        {
          "id": 800,
          "main": "Clear",
          "description": "clear sky",
          "icon": "01d"
        }
      ]
    }
  ]
}
```                

## Rate limits and Pricing
The One Call API 3.0 is a pay-as-you-call service.
|**Plan**|**Service**|**Calls/Month**|**Price(GBP/MONTH)**|
|------------|----------|---------|---------|
|Freemium| ######## |1000| Free|
|Start-Up|######## | 10,000,000 | 30GBP |
|Developer|#######  |100,000,000|140GBP|
|Professional| ###### |1,000,0000,000 |370GBP |
|Expert|####### | 3,000,000,000 | 1200GBP|

