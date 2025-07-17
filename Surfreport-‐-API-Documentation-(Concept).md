# Surfreport
Surfreport offers different weather conditions at various surfing spots. Specific tracking points include surf height, wind speed, tide level, and water temperature. There is also a recommendation feature that advises whether it is okay to surf given the current conditions.

## Endpoints

### ``GET/surfreport/{beachID}``

Retrieve the surf conditions for a unique beach ID.

## Parameters

### Path Parameters

| Parameter | Type | Required? | Description | Constraints |
| --- | --- | --- | --- | --- |
| `{beachID}` | Integer | Required | Numerical ID for individual beaches; retrieved from a list of beaches on the website | Always 6 characters long |

### Query String Parameters

| Parameter | Type | Required? | Description | Constraints |
| --- | --- | --- | --- | --- |
| `days` | Integer | Optional | Number of days listed in the forecast | Max = 7; Default = 3 |
| `units` | Enumerated String | Optional | Specifies whether to use imperial or metric units. With imperial, you get feet and knots. With metric, you get centimeters and kilometers per hour. | Options are “imperial” or “metric”; Default = “imperial” |
| `time` | Integer | Optional | Time of day corresponding to the time zone of the beach being inquired about. | Format is unix time (milliseconds since 1970); time zone is GMT or UTC |

## Request Example

```curl
curl -I -X GET "https://api.openweathermap.org/data/2.5/surfreport?zip=95050&appid=APIKEY&units=imperial&days=2"
```
In the above code, replace "APIKEY" with your API key.

## Response Example

### Example

```curl
{
    "surfreport": [
        {
            "beach": "Santa Cruz",
            "monday": {
                "1pm": {
                    "tide": 5,
                    "wind": 15,
                    "watertemp": 60,
                    "surfheight": 5,
                    "recommendation": "Go surfing!"
                },
                "2pm": {
                    "tide": -1,
                    "wind": 1,
                    "watertemp": 50,
                    "surfheight": 3,
                    "recommendation": "Surfing conditions are okay, not great"
                }
                ...

            }
        }
    ]
}
```

### Schema

| Parameter | Type | Description | 
| --- | --- | --- |
| <code><b>{beach}<b></code> | String | The beach that the user has selected. Beach names use the official names from the National Park Service website. |
| <code><b>{day}<b></code> | Object | The day that the forecast is pulling from. This includes data such as the tide, wind, watertemp, surf height, and a recommendation based on prevailing conditions. |
| <code><b>{time}<b></code> | Integer | The time of day that the readings are being taken from. This is only included in the response if it was specified as a parameter in the request. |
| <code>{day}/{time}/<b>{tide}<b></code> | Integer | The level of the tide at the specified time. Negative integers indicate that the tide is incoming. |
| <code>{day}/{time}/<b>{wind}<b></code> | Integer | The wind speed at the specified time. |
| <code>{day}/{time}/<b>{watertemp}<b></code> | Integer | The temperature of the water. |
| <code>{day}/{time}/<b>{surfheight}<b></code> | Integer | The average height of the waves from the bottom of a wave to the top. |
| <code>{day}/{time}/<b>{recommendation}<b></code> | Ennumerated String | A recommendation of whether it is safe to surf based on the available conditions. Valid values include (1) "Go surfing!", (2) "Surfing conditions are okay, and (3) "Not a good day for surfing". |
