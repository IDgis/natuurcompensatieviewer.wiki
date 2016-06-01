## 1 Inleiding
Voor de koppeling tussen aantastings- en compensatiegebieden in de natuurcompensatieviewer van de provincie Flevoland is de LayerLinkInfo component ontwikkeld gebaseerd op de bestaande FeatureInfo component. Naast de bestaande FeatureInfo functionaliteit voegt deze component extra functionaliteit toe om twee kaartlagen aan elkaar te “linken”. Bij het klikken op een aantastings- of compengebied uit een laag, wordt er een GetMap request gedaan voor het ophalen van het kaartbeeld van een gelinkte laag. Aan dit request wordt een extra parameter toegevoegd. Deze parameter resulteert in een highlight van de bij het aangeklikte gebied behorende aantastings-  of compensatiegebieden. Hierbij wordt gebruik gemaakt van specifieke Geoserver functionaliteit (zie paragraaf 3.2). Naast de highlight in de kaart verschijnt er in een featureinfo scherm een link om naar de highlight gebieden te zoomen. In deze handleiding wordt beschreven hoe de LayerLinkInfo component en de lagen in flamingo cq GeoServer geconfigureerd worden.

## 2 Flamingo configuratie voor natuurcompensatieviewer
### 2.1 Algemeen
Open de beheerpagina van de viewer. 
Voeg de aantastings- en compensatielagen toe aan het gegevensregister van de flamingo instantie (als lagen met attribuutbron). Maak een applicatie met de aantastings- en compensatielagen in de boomstructuur met kaart. Configureer de te tonen featureinfo bij de natuurcompensatielagen. De LayerLinkInfo component voegt automatisch een zoomlink toe aan het feature info resultaat. 

### 2.2 LayerLinkInfo component
Sleep in de Layout manager van de Flamingo admin applicatie het LayerLinkInfo Component in het onderdeel “Map”. Druk op de edit knop van de LayerInfo Component om het configuratie scherm te openen.

![plaatje1](https://cloud.githubusercontent.com/assets/9080474/15708277/0d96071a-27fe-11e6-90d9-a7b420f4dede.png)