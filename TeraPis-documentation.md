![banner-terapis-seljaki](https://github.com/Seljaki/wiki/assets/76446384/45321048-b178-465b-abbd-f1e451a05ded)

# 1 Osnova
Z našim jezikom bomo opisovali parcele in delo na parcelah. Za inspiracijo smo uporabili geoJSON. Prilagojen je za enostavnejšo uporabo in preglednost. Opremljen je z uporabnimi funkcijami za računanje pomembnih vrednosti

```kotlin
plot "Ime" {
  coordinates: [ 
    Point(100.0, 0.0), 
    Point(101.0, 0.0), 
    Point(101.0, 1.0),
    Point(100.0, 1.0), 
    Point(100.0, 0.0) 
  ],
  type: forest
}

work "Sejanje koruze" {
  path: [
    PointT(100.0, 0.0, 20240425T071759Z), 
    PointT(101.0, 0.0, 20240425T071759Z),
    PointT(101.0, 1.0, 20240425T071759Z)
  ],
  action: "planting",
  max-speed: 8,
  implement-width: 3,
  plot: "Ime"
}

work "Pluzenje" {
  action: "plowing",
  max-speed: 12,
  implement-width: 3
}

if plot "Ime" is valid {
  CalculatePath("Ime", "Pluzenje")
  CalculateArea("Ime")
}

if plot "ime" contains "Sejanje koruze" {
  CalculateEfficiency("Ime", "Sejanje koruze")
}

CalculateAverageSpeed("Sejanje koruze")
CalculateAreaCovered("Sejanje koruze")

var_racun = 20 + 10 * 2 – 1
Var_koncno = var_racun / 10 ^ 3
```
![slika](https://github.com/Seljaki/wiki/assets/76446384/05e2f491-8dc6-4243-ad6d-e12aecd0c0a4)


## 1.1 Konstrukti
### 1.1.1 Osnovne enote
Kot osnovne enote bomo imeli:

- realna števila.
  - 1.2, 23, 2321.321311
- timestamp - ki bo sledil ISO 8601 standardu za zapis datuma in časa.
  - 20240425T071759Z
- undefined - služi kot nevtralen element, če ne vpišemo ob nekaterih ključi vrednosti.
- niz.
  - “3.5m”, “Moja njiva”
- rezervirane besede.
  - ` `plot, coordinates, Point, type, forest, field, meadow, work, path, PointT, max-speed, implement-width, if, is valid, contains,  CalculatePath, CalculateArea, CalculateEfficency, CalculateAverageSpeed, CalculateAreaCovered
- koordinati - predstavljeni so z longitude in latitude, torej z dvema koordinatoma
  - (x, y)
### <a name="_toc168855557"></a>1.1.2 Bloki
Blok plot, predstavlja parcele, ki jih opisujemo. Vsebuje koordinate, številko občine in parcele ter njeno vrsto. 

```kotlin
plot  “ime” {
	PLOT-COORDINATES,
	PLOT-PROPERTIES
}
```


Blok work, predstavlja neko delo opravljeno na parceli. Lahko je brez ali z koordinati poti stroja. Če nima poti jo je potrebno izračunati z CalculatePath. Vsebuje tudi dejavnost, ki se je izvedla na parceli ter širino poti 

```kotlin
work “ime” {
	WORK-COORDINATES,
	WORK-PROPERTIES
}
```

Blok coordinates bo opisal poligon, s pomočjo ukazov Point. Vsak koordinat bo povezan z njegovim naslednjikom, ter zadnji s prvim.

coordinates [

`	`POINTS

]

block path bo opisal poligon, s pomočjo ukazov PointT. Vsak koordinat bo povezan z njegovim naslednjikom.
```kotlin
path [
   POINTS-T
]
```
### 1.1.3 Ukazi
Ukaz Point bo uporabljen za prikaz točke znotraj koordinatov. Sprejema vrednosti v longitude in latitude. Toraj vrne točko

Point(REAL, REAL)

Ukaz PointT bo predstavljal premikanje stroja z uvedbo časa. Vrne točko s časom

Point(REAL, REAL, TIMESTAMP)

Izračuna pot stroja za neko dejavnost na neki parceli s timestamp-i.
CalculatePath(STRING, STRING)

Izračuna površino neke parcele v kvadratnih metrih.
CalculateArea(STRING)

Izračuna v % kako hitro je nareto v primerjavi z max efficiency.

CalculateEfficency(STRING, STRING)

Izračuna povprečno hitrost dela.

CalculateAverageSpeed(STRING)

Izračuna koliko površine je bilo obdelane.

CalculateAreaCovered(STRING)

### 1.1.4 Ključi
Ključi za plot:

- type - vrsta parcele, je lahko ena od rezerviranih besed
  - forest, field, meadow

Ključi za work:

- action - dejavnost
  - string
- implement-width - širina delovne poti
  - string, undefined

### 1.1.6 Operacije
Jezik podpira naslednje operacije:
seštevanje (+), odštevanje (-), deljenje (/), množenje (\*), potenciranje (^)
### 1.1.7 Spremenljivke
Spremenljivke deklariramo tako, da njihovoime začnemo z var\_. Torej primer spremenljivke je lahko var\_spremenljivka, del imena so lahko le črke in cifre, kjer so cifre lahko na poljubnem mestu (npr. var\_123test je validno ime).

### 1.1.8 Kontrola toka
Preveri če je plot validen preden gre izvajat operacije.

If plot STRING is valid { TELO }

Preveri če plot vsebuje pot od nekega dela preden gre izvajat operacije.

If plot STRING contains STRING { TELO }


# 2 BNF
Statements -> Statement Statements   
Statements -> Statement  
Statement -> plot PlotDefinition  
Statement -> work WorkDefinition  
Statement -> if If  
Statement -> Function  
Statement -> variable VariableAssigment 
VariableAssigment -> equals Expr 
PlotDefinition -> name lcurly PlotBody rcurly 
PlotBody -> PlotBody2 comma PlotBody  
PlotBody -> PlotBody2 
PlotBody2 -> coordinates Coordinates  
PlotBody2 -> type PlotType 
Coordinates -> comma lsquare Points rsquare 
Points -> Point comma Points  
Points -> Point 
Point -> point lparen Expr comma Expr rparen 
PlotType -> comma forest  
PlotType -> comma field  
WorkDefinition -> name lcurly WorkBody rcurly  
WorkBody -> WorkBody2 comma WorkBody  
WorkBody -> WorkBody2  
WorkBody2 -> path Path  
WorkBody2 -> action Action  
WorkBody2 -> max-speed MaxSpeed  
WorkBody2 -> implement-width ImplementWidth  
WorkBody2 -> plot WorkPlot  
Path -> comma lsquare Pointts rsquare  
Pointts -> Pointt comma Pointts  
Pointts -> Pointt  
Pointt -> pointt lparen Expr comma Expr comma timestamp rparen  
Action -> comma name  
MaxSpeed -> comma Expr  
ImplementWidth -> comma Expr  
WorkPlot -> comma name  
If -> plot name If2  
If2 -> is IfIsValid  
If2 -> contains IfContains  
IfIsValid -> valid lcurly Statements rcurly  
IfContains -> name lcurly Statements rcurly  
Function -> calculatepath lparen name comma name rparen  
Function -> calculatearea lparen name rparen  
Function -> calculateefficiency lparen name comma name rparen  
Function -> calculateareacovered lparen name rparen  
Function -> calculateaveragespeed lparen name rparen  
Expr -> Additive  
Additive -> Multiplicative Additive2  
Additive2 -> plus Multiplicative Additive2  
Additive2 -> minus Multiplicative Additive2  
Additive2 -> ϵ  
Multiplicative -> Exponential Multiplicative2  
Multiplicative2 -> times Exponential Multiplicative2  
Multiplicative2 -> divide Exponential Multiplicative2  
Multiplicative2 -> integer-divide Exponential Multiplicative2  
Multiplicative2 -> ϵ  
Exponential -> Unary Exponential2  
Exponential2 -> pow Unary Exponential2  
Exponential2 -> ϵ  
Unary -> plus Primary  
Unary -> minus Primary  
Unary -> Primary  
Primary -> real   
Primary -> variable   
Primary -> 1paren Additive rparen  



## 2.1 First

|**Neterminal**|**FIRST**|
| :- | :- |
|**Statements**|<p>plot, work, if, variable, calculatepath, calculatearea, calculateefficiency, </p><p>calculateareacovered, calculateaveragespeed</p>|
|**Statement**|<p>plot, work, if, variable, calculatepath, calculatearea, calculateefficiency,</p><p>` `calculateareacovered, calculateaveragespeed</p>|
|**VariableAssigment**|equals|
|**PlotDefinition**|name|
|**PlotBody**|coordinates, type|
|**PlotBody2**|coordinates, type|
|**Coordinates**|comma|
|**Points**|point|
|**Point**|point|
|**PlotType**|comma|
|**WorkDefinition**|name|
|**WorkBody**|plot, path, action, max-speed, implement-width|
|**WorkBody2**|plot, path, action, max-speed, implement-width|
|**Path**|comma|
|**Pointts**|pointt|
|**Pointt**|pointt|
|**Action**|comma|
|**MaxSpeed**|comma|
|**ImplementWidth**|comma|
|**WorkPlot**|comma|
|**If**|plot|
|**If2**|is, contains|
|**IfIsValid**|valid|
|**IfContains**|name|
|**Function**|` `calculatepath, calculatearea, calculateefficiency, calculateareacovered|
|**Expr**|variable, plus, minus, real, lparen|
|**Additive**|variable, plus, minus, real, lparen|
|**Additive2**|plus, minus, ε|
|**Multiplicative**|variable, plus, minus, real, lparen|
|**Multiplicative2**|times, divide, integer-divide, ε|
|**Exponential**|variable, plus, minus, real, lparen|
|**Exponential2**|pow, ε|
|**Unary**|variable, plus, minus, real, lparen|
|**Primary**|variable, real, lparen|



## <a name="_toc168855565"></a>2.2 Follow

|**Neterminal**|**FOLLOW**|
| :- | :- |
|**Statements**|rcurly|
|**Statement**|<p>plot, work, if, variable, rcurly, calculatepath, calculatearea, calculateefficiency,</p><p>` `calculateareacovered</p>|
|**VariableAssigment**|<p>plot, work, if, variable, rcurly, calculatepath, calculatearea, calculateefficiency, </p><p>calculateareacovered</p>|
|**PlotDefinition**|<p>plot, work, if, variable, rcurly, calculatepath, calculatearea, calculateefficiency, </p><p>calculateareacovered</p>|
|**PlotBody**|rcurly|
|**PlotBody2**|rcurly, comma|
|**Coordinates**|rcurly, comma|
|**Points**|rsquare|
|**Point**|comma, rsquare|
|**PlotType**|rcurly, comma|
|**WorkDefinition**|<p>plot, work, if, variable, rcurly, calculatepath, calculatearea, calculateefficiency, </p><p>calculateareacovered</p>|
|**WorkBody**|rcurly|
|**WorkBody2**|rcurly, comma|
|**Path**|rcurly, comma|
|**Pointts**|rsquare|
|**Pointt**|rsquare, comma|
|**Action**|rcurly, comma|
|**MaxSpeed**|rcurly, comma|
|**ImplementWidth**|rcurly, comma|
|**WorkPlot**|rcurly, comma|
|**If**|<p>plot, work, if, variable, rcurly, calculatepath, calculatearea, calculateefficiency, </p><p>calculateareacovered</p>|
|**If2**|<p>plot, work, if, variable, rcurly, calculatepath, calculatearea, calculateefficiency, </p><p>calculateareacovered</p>|
|**IfIsValid**|<p>plot, work, if, variable, rcurly, calculatepath, calculatearea, calculateefficiency, </p><p>calculateareacovered</p>|
|**IfContains**|<p>plot, work, if, variable, rcurly, calculatepath, calculatearea, calculateefficiency, </p><p>calculateareacovered</p>|
|**Function**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea, </p><p>calculateefficiency, calculateareacovered</p>|
|**Expr**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea, </p><p>calculateefficiency, calculateareacovered</p>|
|**Additive**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea, </p><p>calculateefficiency, calculateareacovered</p>|
|**Additive2**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea, </p><p>calculateefficiency, calculateareacovered</p>|
|**Multiplicative**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea, </p><p>calculateefficiency, plus, minus calculateareacovered</p>|
|**Multiplicative2**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea, </p><p>calculateefficiency, plus, minus calculateareacovered</p>|
|**Exponential**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea,</p><p>` `calculateefficiency, plus, minus calculateareacovered, times, divides, integer-divides</p>|
|**Exponential2**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea, </p><p>calculateefficiency, plus, minus calculateareacovered, times, divides, integer-divides</p>|
|**Unary**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea, </p><p>calculateefficiency, plus, minus calculateareacovered, times, divides, integer-divides, pow</p>|
|**Primary**|<p>plot, comma, work, if, variable, rcurly, rparen, calculatepath, calculatearea, </p><p>calculateefficiency, plus, minus calculateareacovered, times, divides, integer-divides, pow</p>|

# 3 Primer programa
## 3.1 Koda

```kotlin
plot "Plot 1" {
  coordinates: [ 
    Point(16.0511,46.4113),
    Point(16.0513,46.4113),
    Point(16.0517,46.4114),
    Point(16.0523,46.4113),
    Point(16.0524,46.4114),
    Point(16.0527,46.4115),
    Point(16.0529,46.4115),
    Point(16.0531,46.4115),
    Point(16.0536,46.4115),
    Point(16.0538,46.4115),
    Point(16.0543,46.4117),
    Point(16.0543,46.4121),
    Point(16.0543,46.4122),
    Point(16.0543,46.4122),
    Point(16.0543,46.4123),
    Point(16.0543,46.4123),
    Point(16.0544,46.4123),
    Point(16.0544,46.4127),
    Point(16.0502,46.4128),
    Point(16.0503,46.4124),
    Point(16.0504,46.4121),
    Point(16.0505,46.4118),
    Point(16.0507,46.4114),
    Point(16.0508,46.4114),
    Point(16.0509,46.4113),
    Point(16.0511,46.4113)
  ],
  type: field
}

work "mowing" {
  action: "mowing",
  max-speed: 10,
  implement-width: 3
}

if plot "Plot 1" is valid {
  CalculatePath("Plot 1", "mowing")
}
```
## 3.2 Izhod programa
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              16.0655,
              46.402
            ],
            [
              16.0655,
              46.402
            ],
            [
              16.0655,
              46.4022
            ],
            [
              16.0655,
              46.4023
            ],
            [
              16.0653,
              46.4022
            ],
            [
              16.064,
              46.4022
            ],
            [
              16.064,
              46.402
            ],
            [
              16.0655,
              46.402
            ]
          ]
        ]
      },
      "properties": {
        "name": "Plot 1",
        "type": "field"
      }
    },
    {
      "type": "Feature",
      "properties": {
        "action": "mowing",
        "max-speed": 10,
        "implement-width": 3,
        "plot": "Plot 1"
      },
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [
            16.064,
            46.402
          ],
          [
            16.064,
            46.402
          ],
          [
            16.064,
            46.40219999999999
          ],
          [
            16.0641,
            46.40219999999999
          ],
          [
            16.0641,
            46.402
          ],
          [
            16.0642,
            46.402
          ],
          [
            16.0642,
            46.40219999999999
          ],
          [
            16.0643,
            46.40219999999999
          ],
          [
            16.0643,
            46.402
          ],
          [
            16.0644,
            46.402
          ],
          [
            16.0644,
            46.40219999999999
          ],
          [
            16.0645,
            46.40219999999999
          ],
          [
            16.0645,
            46.402
          ],
          [
            16.0646,
            46.402
          ],
          [
            16.0646,
            46.40219999999999
          ],
          [
            16.0647,
            46.40219999999999
          ],
          [
            16.0647,
            46.402
          ],
          [
            16.064799999999998,
            46.402
          ],
          [
            16.064799999999998,
            46.40219999999999
          ],
          [
            16.064899999999998,
            46.40219999999999
          ],
          [
            16.064899999999998,
            46.402
          ],
          [
            16.064999999999998,
            46.402
          ],
          [
            16.064999999999998,
            46.40219999999999
          ],
          [
            16.065099999999997,
            46.40219999999999
          ],
          [
            16.065099999999997,
            46.402
          ],
          [
            16.065199999999997,
            46.402
          ],
          [
            16.065199999999997,
            46.40219999999999
          ],
          [
            16.065299999999997,
            46.40219999999999
          ],
          [
            16.065299999999997,
            46.402
          ],
          [
            16.065399999999997,
            46.402
          ],
          [
            16.065399999999997,
            46.40219999999999
          ],
          [
            16.065499999999997,
            46.40219999999999
          ],
          [
            16.065499999999997,
            46.402
          ]
        ]
      }
    }
  ]
}
```
### <a name="_toc168855569"></a>3.2.1 Prikaz izhoda na zemljevidu
Algoritem, ki ga uporabljamo za iskanje najboljše poti je: »Boustrophedon Path Planning«. Kot je vidno na zemljevidu ima naša implementacija algoritma še nekaj hroščev za popravit. 

![slika](https://github.com/Seljaki/wiki/assets/76446384/8324f6c0-80f1-4a45-91f5-f181d2730d8b)
