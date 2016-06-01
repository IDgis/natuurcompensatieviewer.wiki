## 1 Inleiding
Voor de koppeling tussen aantastings- en compensatiegebieden in de natuurcompensatieviewer van de provincie Flevoland is de LayerLinkInfo component ontwikkeld gebaseerd op de bestaande FeatureInfo component. Naast de bestaande FeatureInfo functionaliteit voegt deze component extra functionaliteit toe om twee kaartlagen aan elkaar te “linken”. Bij het klikken op een aantastings- of compengebied uit een laag, wordt er een GetMap request gedaan voor het ophalen van het kaartbeeld van een gelinkte laag. Aan dit request wordt een extra parameter toegevoegd. Deze parameter resulteert in een highlight van de bij het aangeklikte gebied behorende aantastings-  of compensatiegebieden. Hierbij wordt gebruik gemaakt van specifieke Geoserver functionaliteit (zie paragraaf 3.2). Naast de highlight in de kaart verschijnt er in een featureinfo scherm een link om naar de highlight gebieden te zoomen. In deze handleiding wordt beschreven hoe de LayerLinkInfo component en de lagen in flamingo cq GeoServer geconfigureerd worden.

## 2 Flamingo configuratie voor natuurcompensatieviewer
### 2.1 Algemeen
Open de beheerpagina van de viewer. 
Voeg de aantastings- en compensatielagen toe aan het gegevensregister van de flamingo instantie (als lagen met attribuutbron). Maak een applicatie met de aantastings- en compensatielagen in de boomstructuur met kaart. Configureer de te tonen featureinfo bij de natuurcompensatielagen. De LayerLinkInfo component voegt automatisch een zoomlink toe aan het feature info resultaat. 

### 2.2 LayerLinkInfo component
Sleep in de Layout manager van de Flamingo admin applicatie het LayerLinkInfo Component in het onderdeel “Map”. Druk op de edit knop van de LayerInfo Component om het configuratie scherm te openen.

![plaatje1](https://cloud.githubusercontent.com/assets/9080474/15708277/0d96071a-27fe-11e6-90d9-a7b420f4dede.png)

Wanneer er in de flamingo applicatie FeatureInfo lagen geconfigureerd zijn, verschijnen deze onderin het scherm bij “Filter”. Bovendien komen deze lagen terug in de keuzelijsten voor lagen van de LayerLinkInfo Component. In de configuratie kunnen twee FeatureInfo lagen worden geconfigureerd met bijbehorende Highlight laag. De FeatureInfo lagen zijn in de natuurcompensatie viewer lagen die over en weer naar elkaar verwijzen, dit is echter niet noodzakelijk. Bij een FeatureInfo laag moet een attribuut kolom worden geconfigureerd waarvan de waardes gebruikt worden voor het opbouwen van een filter voor de Highlightlaag. Bij de Highlightlaag moet de attribuutkolom worden aangegeven waarop gefilterd wordt. Deze moet overeen komen met het attribuut dat in de sld van de highlight laag wordt gebruikt om de highlightstijl te activeren.

Vink bij Filter de twee lagen aan om de FeatureInfo te activeren. Selecteer de juiste lagen en vul de namen van de attribuut kolommen in (zie afbeelding).

In de tab Layout kan worden aangegeven waar en hoe groot het resultaatwindow wordt weergegeven.  In het onderstaande voorbeeld wordt de grootte met een percentage bepaald, zodat het window kleiner is op een kleiner scherm.

![plaatje2](https://cloud.githubusercontent.com/assets/9080474/15708330/5d926984-27fe-11e6-9653-5d8b70447c90.png)

## 3 Inrichten van servicelagen in Geoserver
### 3.1 Inleiding
Naast de flamingo component vormen de servicealagen in Geoserver een essentiëel onderdeel van de natuurcompensatie viewer. De twee lagen, aantastings- en compensatiegebieden, dienen op de juiste manier, met de juiste stijl geconfigureerd te zijn.  Let er wel op dat er in flamingo fouten kunnen optreden wanneer er “fouten” in de services ontstaan nadat de services zijn gewijzigd. Flamingo verwacht o.a. dat alle stijlen bij WMS lagen een Title hebben. Ook treedt er een probleem op wanneer er FeatureTypes bestaan met spaties in de naam (mag in Geoserver, maar is niet conform de standaard).


### 3.2 Kaartlagen en featuretypes:
In GeoServer dienen de volgende WMS lagen en WFS featuretypes te worden geconfigureerd:
 – aantastingsgebieden
 – compensatiegebieden

Ten behoeve van de natuurcompensatie viewer zijn er aan bovenstaande lagen applicatie specifieke styles (sld's) gekoppeld (zie bijlages). In deze sld's wordt gebruik gemaakt GeoServer functionaliteit om variabelen te vullen vanuit het GetMap request met zgn env parameters. De env parameters id_aantast resp. id_compens dragen er zorg voor dat de aantastings- of compensatielaag wordt gefilterd en de aantastings/compensatie gebieden met een highlight worden weergegeven nadat een bijbehorende compensatie/aantastingsgebied is aangeklikt. Hieronder wordt een stukje van een sld getoond waarin een env parameter wordt gebruikt om de waarde voor id_aantast te vullen:

 `                        <PropertyIsEqualTo>`
                            `<PropertyName>id_aantast</PropertyName>`
                             `<ogc:Function name="env">`
                               `<ogc:Literal>id_aantast</ogc:Literal>`
                                `<Literal>0</Literal>`
                             `</ogc:Function>`
                        `</PropertyIsEqualTo>`


Naast deze gebruikers variabelen om te filteren cq highlighten wordt er gebruik gemaakt van een speciale geoserver variabele, wms_scale_denominator. Deze variabele wordt gevuld met de huidige zoomschaal. Deze schaal wordt gebruikt om de gebieden afhankelijk van de huidige zoomschaal op een bepaald manier weer te geven (zie ook 3.3).

 `		            <PropertyIsGreaterThan>`
                                 `<ogc:Function name="env">`
                                   `<ogc:Literal>wms_scale_denominator</ogc:Literal>`
                               `</ogc:Function>`
                                `<Literal>100000</Literal>`
                            `</PropertyIsGreaterThan>`

Hoe dit werkt wordt uitgelegd in: http://docs.geoserver.org/2.8.x/en/user/styling/sld-extensions/substitution.html

### 3.3 Kaartsymbologie-styling:
Kleine compensatie- en aantastingsvlakken zijn op op kleinere schaal (schaal Flevoland) moeilijk zichtbaar. Door deze vlakken op een kleinere schaal (bijv. > 50.000) als een punt weer te geven blijft de locatie van deze vlakken in beeld. Naast de schaal is ook de oppervlakte van de vlakken van belang bij het al dan niet weergeven van een vlak als punt. In de bijlagen 1 en 2 zijn voorbeeld sld's weergegeven waar de wijze van weergeven van de gebieden afhankelijk is van de zoomschaal en de oppervlakte.
Naast de standaardstijl is eveneens een highlight stijl geconfigureerd (de laatste rule in de sld's).  Als het filter bij deze rule leidt tot het selecteren van gebiden dan worden deze gebieden bovenop getekend met de geconfigureerde highlight style.
![plaatje3](https://cloud.githubusercontent.com/assets/9080474/15708434/d220667a-27fe-11e6-9ebd-64f752a7ea55.png)


## Bijlage 1: SLD tbv Aantasting

<?xml version="1.0" encoding="ISO-8859-1"?>
<StyledLayerDescriptor version="1.0.0"
    xsi:schemaLocation="http://www.opengis.net/sld http://schemas.opengis.net/sld/1.0.0/StyledLayerDescriptor.xsd"
    xmlns="http://www.opengis.net/sld" xmlns:ogc="http://www.opengis.net/ogc"
    xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    
    <NamedLayer>
        <Name>aantasting</Name>
        <UserStyle>
            <FeatureTypeStyle>           
                <Rule>
                    <Filter xmlns="http://www.opengis.net/ogc">
                        <And>
                            <PropertyIsGreaterThan>
                                <ogc:Function name="area">
                                    <PropertyName>wkb_geometry</PropertyName>
                                </ogc:Function>
                                <Literal>80000</Literal>
                            </PropertyIsGreaterThan>
                            <PropertyIsGreaterThan>
                                <ogc:Function name="env">
                                    <ogc:Literal>wms_scale_denominator</ogc:Literal>
                                </ogc:Function>
                                <Literal>100000</Literal>
                            </PropertyIsGreaterThan>
                        </And>
                    </Filter> 
                    <PolygonSymbolizer>
                        <Fill>
                            <CssParameter name="fill">#FFBEBE
                            </CssParameter>
                        </Fill>
                        <Stroke>
                            <CssParameter name="stroke">#FF0000</CssParameter>
                            <CssParameter name="stroke-width">0.5</CssParameter>
                        </Stroke>
                    </PolygonSymbolizer> 
                </Rule>
                <Rule>
                    <Filter xmlns="http://www.opengis.net/ogc">
                        <And>
                            <PropertyIsLessThan>
                                <ogc:Function name="area">
                                    <PropertyName>wkb_geometry</PropertyName>
                                </ogc:Function>
                                <Literal>80000</Literal>
                            </PropertyIsLessThan>
                            <PropertyIsGreaterThan>
                                <ogc:Function name="env">
                                    <ogc:Literal>wms_scale_denominator</ogc:Literal>
                                </ogc:Function>
                                <Literal>100000</Literal>
                            </PropertyIsGreaterThan>
                        </And>
                    </Filter> 
                    <PointSymbolizer>
                        <Geometry>
                            <ogc:Function name="centroid">
                                <ogc:PropertyName>wkb_geometry</ogc:PropertyName>
                            </ogc:Function>
                        </Geometry>
                        <Graphic>
                            <Mark>
                                <WellKnownName>circle</WellKnownName>
                                <Fill>
                                    <CssParameter name="fill">#FFBEBE</CssParameter>
                                </Fill>
                                <Stroke>
                                    <CssParameter name="stroke">#FF0000</CssParameter>
                                    <CssParameter name="stroke-width">1</CssParameter>
                                </Stroke>
                            </Mark>
                            <Size>6</Size>
                        </Graphic>
                    </PointSymbolizer>
                </Rule>
                <Rule>
                    <Filter xmlns="http://www.opengis.net/ogc">
                        <PropertyIsLessThan>
                            <ogc:Function name="env">
                                <ogc:Literal>wms_scale_denominator</ogc:Literal>
                            </ogc:Function>
                            <Literal>100000</Literal>
                        </PropertyIsLessThan>
                    </Filter> 
                    <PolygonSymbolizer>
                        <Fill>
                            <CssParameter name="fill">#FFBEBE
                            </CssParameter>
                        </Fill>
                        <Stroke>
                            <CssParameter name="stroke">#FF0000</CssParameter>
                            <CssParameter name="stroke-width">0.5</CssParameter>
                        </Stroke>
                    </PolygonSymbolizer>  
                </Rule>  
                <Rule>
                    <Filter xmlns="http://www.opengis.net/ogc">
                        <PropertyIsEqualTo>
                            <PropertyName>id_aantast</PropertyName>
                            <ogc:Function name="env">
                                <ogc:Literal>id_aantast</ogc:Literal>
                                <Literal>0</Literal>
                            </ogc:Function>
                        </PropertyIsEqualTo>
                    </Filter> 
                    <PolygonSymbolizer>
                        <Fill>
                            <CssParameter name="fill">#FFBEBE
                            </CssParameter>
                        </Fill>
                        <Stroke>
                            <CssParameter name="stroke">#FF0000</CssParameter>
                            <CssParameter name="stroke-width">4</CssParameter>
                        </Stroke>
                    </PolygonSymbolizer> 
                </Rule>
            </FeatureTypeStyle> 
        </UserStyle>
    </NamedLayer>
</StyledLayerDescriptor>

<?xml version="1.0" encoding="ISO-8859-1"?>
<StyledLayerDescriptor version="1.0.0"
    xsi:schemaLocation="http://www.opengis.net/sld http://schemas.opengis.net/sld/1.0.0/StyledLayerDescriptor.xsd"
    xmlns="http://www.opengis.net/sld" xmlns:ogc="http://www.opengis.net/ogc"
    xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <NamedLayer>
        <Name>compensatie</Name>
        <UserStyle>
            <FeatureTypeStyle>           
                <Rule>
                    <Filter xmlns="http://www.opengis.net/ogc">
                        <And>
                            <PropertyIsGreaterThan>
                                <ogc:Function name="area">
                                    <PropertyName>wkb_geometry</PropertyName>
                                </ogc:Function>
                                <Literal>80000</Literal>
                            </PropertyIsGreaterThan>
                            <PropertyIsGreaterThan>
                                <ogc:Function name="env">
                                    <ogc:Literal>wms_scale_denominator</ogc:Literal>
                                </ogc:Function>
                                <Literal>100000</Literal>
                            </PropertyIsGreaterThan>
                        </And>
                    </Filter> 
                    <PolygonSymbolizer>
                        <Fill>
                            <CssParameter name="fill">#CFF3BB
                            </CssParameter>
                        </Fill>
                        <Stroke>
                            <CssParameter name="stroke">#70F32C</CssParameter>
                            <CssParameter name="stroke-width">0.5</CssParameter>
                        </Stroke>
                    </PolygonSymbolizer> 
                </Rule>
                <Rule>
                    <Filter xmlns="http://www.opengis.net/ogc">
                        <And>
                            <PropertyIsLessThan>
                                <ogc:Function name="area">
                                    <PropertyName>wkb_geometry</PropertyName>
                                </ogc:Function>
                                <Literal>80000</Literal>
                            </PropertyIsLessThan>
                            <PropertyIsGreaterThan>
                                <ogc:Function name="env">
                                    <ogc:Literal>wms_scale_denominator</ogc:Literal>
                                </ogc:Function>
                                <Literal>100000</Literal>
                            </PropertyIsGreaterThan>
                        </And>
                    </Filter> 
                    <PointSymbolizer>
                        <Geometry>
                            <ogc:Function name="centroid">
                                <ogc:PropertyName>wkb_geometry</ogc:PropertyName>
                            </ogc:Function>
                        </Geometry>
                        <Graphic>
                            <Mark>
                                <WellKnownName>circle</WellKnownName>
                                <Fill>
                                    <CssParameter name="fill">#CFF3BB</CssParameter>
                                </Fill>
                                <Stroke>
                                    <CssParameter name="stroke">#70F32C</CssParameter>
                                    <CssParameter name="stroke-width">1</CssParameter>
                                </Stroke>
                            </Mark>
                            <Size>6</Size>
                        </Graphic>
                    </PointSymbolizer>
                </Rule>
                <Rule>
                    <Filter xmlns="http://www.opengis.net/ogc">
                        <PropertyIsLessThan>
                            <ogc:Function name="env">
                                <ogc:Literal>wms_scale_denominator</ogc:Literal>
                            </ogc:Function>
                            <Literal>100000</Literal>
                        </PropertyIsLessThan>
                    </Filter> 
                    <PolygonSymbolizer>
                        <Fill>
                            <CssParameter name="fill">#CFF3BB
                            </CssParameter>
                        </Fill>
                        <Stroke>
                            <CssParameter name="stroke">#70F32C</CssParameter>
                            <CssParameter name="stroke-width">0.5</CssParameter>
                        </Stroke>
                    </PolygonSymbolizer>  
                </Rule>
                <Rule>
                    <Filter xmlns="http://www.opengis.net/ogc">
                        <PropertyIsEqualTo>
                            <PropertyName>id_compens</PropertyName>
                            <ogc:Function name="env">
                                <ogc:Literal>id_compens</ogc:Literal>
                                <Literal>0</Literal>
                            </ogc:Function>
                        </PropertyIsEqualTo>
                    </Filter> 
                    <PolygonSymbolizer>
                        <Fill>
                            <CssParameter name="fill">#CFF3BB
                            </CssParameter>
                        </Fill>
                        <Stroke>
                            <CssParameter name="stroke">#00FFFF</CssParameter>
                            <CssParameter name="stroke-width">4</CssParameter>
                        </Stroke>
                    </PolygonSymbolizer> 
                </Rule>
            </FeatureTypeStyle> 
        </UserStyle>
    </NamedLayer>
</StyledLayerDescriptor>
> > <StyledLayerDescriptor version="1.0.0"
> >     xsi:schemaLocation="http://www.opengis.net/sld http://schemas.opengis.net/sld/1.0.0/StyledLayerDescriptor.xsd"
> >     xmlns="http://www.opengis.net/sld" xmlns:ogc="http://www.opengis.net/ogc"
> >     xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
> >     
> >     <NamedLayer>
> >         <Name>aantasting</Name>
> >         <UserStyle>
> >             <FeatureTypeStyle>           
> >                 <Rule>
> >                     <Filter xmlns="http://www.opengis.net/ogc">
> >                         <And>
> >                             <PropertyIsGreaterThan>
> >                                 <ogc:Function name="area">
> >                                     <PropertyName>wkb_geometry</PropertyName>
> >                                 </ogc:Function>
> >                                 <Literal>80000</Literal>
> >                             </PropertyIsGreaterThan>
> >                             <PropertyIsGreaterThan>
> >                                 <ogc:Function name="env">
> >                                     <ogc:Literal>wms_scale_denominator</ogc:Literal>
> >                                 </ogc:Function>
> >                                 <Literal>100000</Literal>
> >                             </PropertyIsGreaterThan>
> >                         </And>
> >                     </Filter> 
> >                     <PolygonSymbolizer>
> >                         <Fill>
> >                             <CssParameter name="fill">#FFBEBE
> >                             </CssParameter>
> >                         </Fill>
> >                         <Stroke>
> >                             <CssParameter name="stroke">#FF0000</CssParameter>
> >                             <CssParameter name="stroke-width">0.5</CssParameter>
> >                         </Stroke>
> >                     </PolygonSymbolizer> 
> >                 </Rule>
> >                 <Rule>
> >                     <Filter xmlns="http://www.opengis.net/ogc">
> >                         <And>
> >                             <PropertyIsLessThan>
> >                                 <ogc:Function name="area">
> >                                     <PropertyName>wkb_geometry</PropertyName>
> >                                 </ogc:Function>
> >                                 <Literal>80000</Literal>
> >                             </PropertyIsLessThan>
> >                             <PropertyIsGreaterThan>
> >                                 <ogc:Function name="env">
> >                                     <ogc:Literal>wms_scale_denominator</ogc:Literal>
> >                                 </ogc:Function>
> >                                 <Literal>100000</Literal>
> >                             </PropertyIsGreaterThan>
> >                         </And>
> >                     </Filter> 
> >                     <PointSymbolizer>
> >                         <Geometry>
> >                             <ogc:Function name="centroid">
> >                                 <ogc:PropertyName>wkb_geometry</ogc:PropertyName>
> >                             </ogc:Function>
> >                         </Geometry>
> >                         <Graphic>
> >                             <Mark>
> >                                 <WellKnownName>circle</WellKnownName>
> >                                 <Fill>
> >                                     <CssParameter name="fill">#FFBEBE</CssParameter>
> >                                 </Fill>
> >                                 <Stroke>
> >                                     <CssParameter name="stroke">#FF0000</CssParameter>
> >                                     <CssParameter name="stroke-width">1</CssParameter>
> >                                 </Stroke>
> >                             </Mark>
> >                             <Size>6</Size>
> >                         </Graphic>
> >                     </PointSymbolizer>
> >                 </Rule>
> >                 <Rule>
> >                     <Filter xmlns="http://www.opengis.net/ogc">
> >                         <PropertyIsLessThan>
> >                             <ogc:Function name="env">
> >                                 <ogc:Literal>wms_scale_denominator</ogc:Literal>
> >                             </ogc:Function>
> >                             <Literal>100000</Literal>
> >                         </PropertyIsLessThan>
> >                     </Filter> 
> >                     <PolygonSymbolizer>
> >                         <Fill>
> >                             <CssParameter name="fill">#FFBEBE
> >                             </CssParameter>
> >                         </Fill>
> >                         <Stroke>
> >                             <CssParameter name="stroke">#FF0000</CssParameter>
> >                             <CssParameter name="stroke-width">0.5</CssParameter>
> >                         </Stroke>
> >                     </PolygonSymbolizer>  
> >                 </Rule>  
> >                 <Rule>
> >                     <Filter xmlns="http://www.opengis.net/ogc">
> >                         <PropertyIsEqualTo>
> >                             <PropertyName>id_aantast</PropertyName>
> >                             <ogc:Function name="env">
> >                                 <ogc:Literal>id_aantast</ogc:Literal>
> >                                 <Literal>0</Literal>
> >                             </ogc:Function>
> >                         </PropertyIsEqualTo>
> >                     </Filter> 
> >                     <PolygonSymbolizer>
> >                         <Fill>
> >                             <CssParameter name="fill">#FFBEBE
> >                             </CssParameter>
> >                         </Fill>
> >                         <Stroke>
> >                             <CssParameter name="stroke">#FF0000</CssParameter>
> >                             <CssParameter name="stroke-width">4</CssParameter>
> >                         </Stroke>
> >                     </PolygonSymbolizer> 
> >                 </Rule>
> >             </FeatureTypeStyle> 
> >         </UserStyle>
> >     </NamedLayer>
> > </StyledLayerDescriptor>

> > ## Bijlage 2: SLD tbv compensatie

> <?xml version="1.0" encoding="ISO-8859-1"?>
> <StyledLayerDescriptor version="1.0.0"
>     xsi:schemaLocation="http://www.opengis.net/sld http://schemas.opengis.net/sld/1.0.0/StyledLayerDescriptor.xsd"
>     xmlns="http://www.opengis.net/sld" xmlns:ogc="http://www.opengis.net/ogc"
>     xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
>     <NamedLayer>
>         <Name>compensatie</Name>
>         <UserStyle>
>             <FeatureTypeStyle>           
>                 <Rule>
>                     <Filter xmlns="http://www.opengis.net/ogc">
>                         <And>
>                             <PropertyIsGreaterThan>
>                                 <ogc:Function name="area">
>                                     <PropertyName>wkb_geometry</PropertyName>
>                                 </ogc:Function>
>                                 <Literal>80000</Literal>
>                             </PropertyIsGreaterThan>
>                             <PropertyIsGreaterThan>
>                                 <ogc:Function name="env">
>                                     <ogc:Literal>wms_scale_denominator</ogc:Literal>
>                                 </ogc:Function>
>                                 <Literal>100000</Literal>
>                             </PropertyIsGreaterThan>
>                         </And>
>                     </Filter> 
>                     <PolygonSymbolizer>
>                         <Fill>
>                             <CssParameter name="fill">#CFF3BB
>                             </CssParameter>
>                         </Fill>
>                         <Stroke>
>                             <CssParameter name="stroke">#70F32C</CssParameter>
>                             <CssParameter name="stroke-width">0.5</CssParameter>
>                         </Stroke>
>                     </PolygonSymbolizer> 
>                 </Rule>
>                 <Rule>
>                     <Filter xmlns="http://www.opengis.net/ogc">
>                         <And>
>                             <PropertyIsLessThan>
>                                 <ogc:Function name="area">
>                                     <PropertyName>wkb_geometry</PropertyName>
>                                 </ogc:Function>
>                                 <Literal>80000</Literal>
>                             </PropertyIsLessThan>
>                             <PropertyIsGreaterThan>
>                                 <ogc:Function name="env">
>                                     <ogc:Literal>wms_scale_denominator</ogc:Literal>
>                                 </ogc:Function>
>                                 <Literal>100000</Literal>
>                             </PropertyIsGreaterThan>
>                         </And>
>                     </Filter> 
>                     <PointSymbolizer>
>                         <Geometry>
>                             <ogc:Function name="centroid">
>                                 <ogc:PropertyName>wkb_geometry</ogc:PropertyName>
>                             </ogc:Function>
>                         </Geometry>
>                         <Graphic>
>                             <Mark>
>                                 <WellKnownName>circle</WellKnownName>
>                                 <Fill>
>                                     <CssParameter name="fill">#CFF3BB</CssParameter>
>                                 </Fill>
>                                 <Stroke>
>                                     <CssParameter name="stroke">#70F32C</CssParameter>
>                                     <CssParameter name="stroke-width">1</CssParameter>
>                                 </Stroke>
>                             </Mark>
>                             <Size>6</Size>
>                         </Graphic>
>                     </PointSymbolizer>
>                 </Rule>
>                 <Rule>
>                     <Filter xmlns="http://www.opengis.net/ogc">
>                         <PropertyIsLessThan>
>                             <ogc:Function name="env">
>                                 <ogc:Literal>wms_scale_denominator</ogc:Literal>
>                             </ogc:Function>
>                             <Literal>100000</Literal>
>                         </PropertyIsLessThan>
>                     </Filter> 
>                     <PolygonSymbolizer>
>                         <Fill>
>                             <CssParameter name="fill">#CFF3BB
>                             </CssParameter>
>                         </Fill>
>                         <Stroke>
>                             <CssParameter name="stroke">#70F32C</CssParameter>
>                             <CssParameter name="stroke-width">0.5</CssParameter>
>                         </Stroke>
>                     </PolygonSymbolizer>  
>                 </Rule>
>                 <Rule>
>                     <Filter xmlns="http://www.opengis.net/ogc">
>                         <PropertyIsEqualTo>
>                             <PropertyName>id_compens</PropertyName>
>                             <ogc:Function name="env">
>                                 <ogc:Literal>id_compens</ogc:Literal>
>                                 <Literal>0</Literal>
>                             </ogc:Function>
>                         </PropertyIsEqualTo>
>                     </Filter> 
>                     <PolygonSymbolizer>
>                         <Fill>
>                             <CssParameter name="fill">#CFF3BB
>                             </CssParameter>
>                         </Fill>
>                         <Stroke>
>                             <CssParameter name="stroke">#00FFFF</CssParameter>
>                             <CssParameter name="stroke-width">4</CssParameter>
>                         </Stroke>
>                     </PolygonSymbolizer> 
>                 </Rule>
>             </FeatureTypeStyle> 
>         </UserStyle>
>     </NamedLayer>
> </StyledLayerDescriptor>


