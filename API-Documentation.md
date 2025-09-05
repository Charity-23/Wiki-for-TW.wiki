# OpenWeatherMap: One Call API 3.0
---
## Overview

The **One call API 3.0** is an in-depth weather data resource from OpenWeatherMap that returns collective data in a single request.


## Base URL

 `yaml`
```yaml

    https://openweathermap.org/api/one-call-3.0/
```

## Authentication
All request require an **API key** (appid) obtained after signup on [OpenWeather](https://www.openweather.org/).

Pass the key as **query parameter**
```http    
?appid=Your_API_key
```
**Example**
```http
https://api.openweathermap.org/data/3.0/onecall?lat=33.44&lon=-94.04&appid=YOUR_API_KEY
```
---

# Endpoints
 
There are **five main endpoints** in One Call API 3.0 weather data.

* **Current Weather and Forecasts**
```http
GET /onecall
```
* **Weather Data for Any Timestamp (Historical)**
```http
GET /onecall/timemachine
```

* **Daily Aggregation**
```http
GET /onecall/daily_summary
``` 

* **Weather Overview**
```http
GET /onecall/overview
```

* **AI Weather Assistant**

```http
GET /onecall/weather/assistant
```
---

## Parameters

|**Parameters**|**Type**|**Required**|**Description**|
|--------------|--------|------------|----------------|
|`lat`|Float| Yes| Latitude of the location (e.g., `33.44`).|
|`lon`|Float| Yes| Longitude of the location (e.g., `-94.04`).|
|`dt`|Float| Yes for timemachine| UNIX timestamp (in seconds) to request historical data.|
|`appid`|String| Yes| Your API key (Application Identifier).|
|`units` |String| No| Units of measurement. Options: `standard` (Kelvin), `metric` (°C), `imperial` (°F). Default: `standard`. |
|`lang`|String| No| Language for weather condition descriptions. Default: `en`. |
|`exclude`| String| No| Exclude parts of the weather data to reduce response size. Options: `current`, `minutely`, `hourly`, `daily`, `alerts`.|

### GET Current Weather and Forecast
Retrieve current, hourly, and daily forecast data by latitude and longitude.

**Example Request**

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
   }
}
~~~           

### GET Historical Weather (Timestamp)

Retrieve weather data for a specific past time by latitude, longitude, and UNIX timestamp (`dt`).

**Example Request**
```http
GET https://api.openweathermap.org/data/3.0/onecall/timemachine?lat=39.099724&lon=-94.578331&dt=1643803200&units=imperial&appid=YOUR_API_KEY
```
**Example Response** `200 OK`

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

## Rate Limits and Pricing

The **One Call API 3.0** is billed on a **pay-as-you-call** basis or by monthly subscription.

| **Plan**        | **Calls / Day**           | **Calls / Month**    | **Price (GBP/Month)** |
|------------------|---------------------------|-----------------------|------------------------|
| Freemium         | 1,000 (per day)           | ~30,000               | Free                  |
| Start-Up         | -                         | 10,000,000            | £30                   |
| Developer        | -                         | 100,000,000           | £140                  |
| Professional     | -                         | 1,000,000,000         | £370                  |
| Expert           | -                         | 3,000,000,000         | £1,200                |

> **Note:**  
> - First **1,000 calls/day are free**.  
> - After that, additional calls cost **£0.0012 each** under the pay-as-you-go model.  
> - Subscription plans increase per-minute and monthly limits.

## Error Response

|**Error**|**Description**|
|---------|------------------------------|
|`401`| Issue with the API key: No API key, API key not activated, Wrong API key, API key for free calls only|
|`404`| As a result of incorrect request format or wrong city |
|`429`| Exceeding the request limit of your subscription |
|`500`| Contact the support team by email |
|`502`| Contact support |
|`503`| Contact support |
|`400000`|Making request for certain period of data not covered by your subscription plan|



---