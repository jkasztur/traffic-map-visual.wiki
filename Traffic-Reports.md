## Downloading: 
Traffic reports are downloaded from [http://aplikace.policie.cz/dopravni-informace/Default.aspx](http://aplikace.policie.cz/dopravni-informace/Default.aspx) in XML format using the `getTrafficReports()` method in the `TrafficReportsDataDownloader` class. This method returns a `NodeList` object which contains nodes with elements representing the traffic report.

## Mapping:
Downloaded reports stored in a `NodeList` are mapped to a Java object using `DOM` with a current weather object already attached. Afterwards, they are mapped to a `JSON` object using the `FasterXML/Jackson API`.
(For more information regarding the weather object please see [this](https://github.com/jkasztur/traffic-map-visual/wiki/Weather)) 