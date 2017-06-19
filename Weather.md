## Downloading
An up-to-date weather object is downloaded using the OpenWeather API based on the traffic report's location. This object is later attached to the corresponding traffic report object.

## Representation
Newly downloaded object is represented as a `CurrentWeather` object (as defined [here](https://github.com/akapribot/OWM-JAPIs/)). Afterwards, all the essential weather information is mapped to a JSON using a custom serializer. 
Following example demonstrates a weather object in its JSON form:
`{"currentTemp":"27.98","maxTemp":"29.0","minTemp":"27.0","pressure":"1020.0","humidity":"30.0","windSpeed":"2.6","windDegrees":"140.0","windDirection":"SE","weatherDesc":"clear sky","weatherName":"Clear","weatherIcon":"http://openweathermap.org/img/w/01d.png","locationName":"Rokycany"}`




