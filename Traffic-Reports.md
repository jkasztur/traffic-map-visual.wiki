## Downloading: 
Traffic reports are downloaded from [http://aplikace.policie.cz/dopravni-informace/Default.aspx](http://aplikace.policie.cz/dopravni-informace/Default.aspx) in XML format using the `getTrafficReports()` method in the `TrafficReportsDataDownloader` class. This method returns a `NodeList` object which contains nodes with elements representing the traffic report.

## Mapping:
Downloaded reports stored in a `NodeList` are mapped to a Java object using `DOM` with a current weather object already attached. Afterwards, they are mapped to a `JSON` object using the `FasterXML/Jackson API`.
(For more information regarding the weather object please see [this](https://github.com/jkasztur/traffic-map-visual/wiki/Weather)) 

## Updating:
To maintain the reports fresh and up-to-date, they are updated every 30 minutes.

## Representation:
Traffic reports contain all the essential information regarding the event itself as well as a current weather report from a nearby location.
Following specimen illustrates a traffic report in its final form represented as a JSON object:

`{"message":"Od 19.6.2017 17:25 do 18:30; v ulicích Boženy Němcové, Žižkova v obci Rokycany , délka 57m; nehoda; probíhají záchranné a vyprošťovací práce, nebezpečí; havarované vozidlo; chodec x motocykl, se zraněním.","localWeather":{"currentTemp":"27.98","maxTemp":"29.0","minTemp":"27.0","pressure":"1020.0","humidity":"30.0","windSpeed":"2.6","windDegrees":"140.0","windDirection":"SE","weatherDesc":"clear sky","weatherName":"Clear","weatherIcon":"http://openweathermap.org/img/w/01d.png","locationName":"Rokycany"},"activeFrom":"2017-06-19T17:25:00+02:00","activeTo":"2017-06-19T18:30:00+02:00","region":"Plzeňský kraj","district":"Rokycany","primaryLocalization":"v ulicích Boženy Němcové, Žižkova v obci Rokycany , délka 57m","infoText":"nehoda; probíhají záchranné a vyprošťovací práce, nebezpečí; havarované vozidlo; chodec x motocykl, se zraněním.","start":{"lat":49.733788,"lng":13.590645},"end":{"lat":49.73374,"lng":13.58989}}`