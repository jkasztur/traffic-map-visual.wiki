The statistical data is pulled from [vdb.czso.cz](https://vdb.czso.cz/vdbvo2/faces/cs/index.jsf?page=vystup-objekt-vyhledavani&pvo=KRI08&vyhltext=nehod&bkvt=bmVob2Q.&z=T&f=TABULKA&katalog=all&evo=v240_!_VUZEMI97-100-101mv_1&c=v3~8__RP2016).  

We saved the raw data into `resources/raw_statistic_data.xml`, as it would be useless, to download the file every time the app is started. The data never change.  
Then we created `Region` and `District` classes, that extend `AbstractStatistics` class. The classes have the same parameters, but I think it's better to have them separate to distinguish between them.  
The `StatisticsUtil` class is used to pull data from the raw xml document. We used XPath `//uzemi/element[@ID = 'px' ]/text` to get region name and `//udaj[uze = 'px'][y]/hod` to get values. `x` ranges from 1 to 89(p90 is total for Czech Republic) and `y` ranges from 1 to 6.  
Obtained Region/District objects are then parsed to JSON and then to the webpage. One parsed region object looks like this:  
`{
    "id": "p1",
    "name": "Hlavní město Praha",
    "totalAccidents": 22876,
    "drunkDriving": 422,
    "killedPersons": 21,
    "seriouslyInjured": 194,
    "slightlyInjured": 1983,
    "propertyDamage": 1404830.7
  }`
