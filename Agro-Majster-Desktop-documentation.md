
![image](https://github.com/Seljaki/wiki/assets/76446384/04ce2d0c-471b-4adf-a4a9-8555e48f566e)

# About Agro Majster Desktop Pro+

Agro Majster Desktop Pro+ is a desktop app for managing data for the [Agro Majster rest server](https://github.com/Seljaki/server).

## Prerequisites

To build and run this software you will need:  
- [Agro Majster rest server](https://github.com/Seljaki/server)  
- Gradle version 8+
- Java version 18

## Configuring and running the app

1. Open the project in IntelliJ
2. Run the Desktop config

## Building the app

Run ```./gradlew build```

# Namizna aplikacija (Agro Majster Desktop Pro+)
## Opis
Agro Majster Desktop Pro+ je namizna aplikacija za upravljanje podatkov za [Agro Majster rest server](https://github.com/Seljaki/server). Namenjena je za screjpanje polje iz GERK-a ter pridobitev firm s spleta. Vključuje tudi faker podatkov, v primeru, da scraper ne deluje. Omogoča ogled in urejanje vseh podatkov na strežniku.
## Glavne funkcionalnosti
### Prijava / shranjevanje podatkov o prijavi
Za prijavo uporabimo REST vmesnik. Po uspešni prijavi si shranimo podatke o stržniku v json datoteko.  
Koda za shranjevanje podatkov.
```kotlin
@Serializable
class LoginInfo(val username: String, val token: String, val hostname: String)

fun storeLoginInfo(loginInfo: LoginInfo) {
    val json = Json.encodeToString(loginInfo)
    File("loginInfo.json").writeText(json)
}

fun loadLoginInfo(): LoginInfo? {
    try {
        val json = File("loginInfo.json").readText()
        return Json.decodeFromString<LoginInfo>(json)
    } catch (e: Exception) {
        println("No login info found")
    }
    return null
}

fun logOut() {
    try {
        File("loginInfo.json").delete()
    } catch (e: Exception) {
        println("Error deleting file")
    }
}
```
Login funkcija:
Za http requeste uporabljamo knjižnico ktor client.
```kotlin
suspend fun login(username: String, password: String): String? {
    val client = getClient()
    val response = client.post("/auth/login") {
        contentType(ContentType.Application.Json)
        setBody(
            buildJsonObject {
                put("username", username)
                put("password", password)
            }.toString()
        )
    }
    if (response.status.value in 200..299) {
        val json = Json.parseToJsonElement(response.bodyAsText()).jsonObject
        return json["token"]?.jsonPrimitive?.content
    }
    return null
}
```

### Scraper GERK podatkov
#### Scraper povezave do datotek
GERK nima javno dostopnega vmesnika za pridobitev polj, ampak mesečno objavijo zip datoteko z najnovejšimi podatki.
Zato je vedno drugačna povezava do datoteke. Naslednja funckiaj pridobi prvo povezavo:
```kotlin
fun scrapeGERForLink(urlToScrape: String = "https://rkg.gov.si/arhiv/GERK/"): String? {
    var link: String? = null
    skrape(BrowserFetcher) { // <--- pass BrowserFetcher to include rendered JS
        request {
            url = urlToScrape
            timeout = 15000

        }
        response {
            htmlDocument {
                //println(text)
                a {
                    findAll {
                        //println(eachLink)
                        for (entry in eachLink.entries.iterator()) {
                            if(entry.value.contains(".zip")) {
                                link = "https://rkg.gov.si/arhiv/GERK/" + entry.value
                                return@findAll
                            }
                        }
                    }
                }
            }
        }
    }

    return link
}
```
#### Prenos GERK zip-a
Za prenos datoteke imamo napisano funkcijo, ki prejeme povezavo do datoteke in jo asihrono prenese v temp direktorij in jo nato kopira v lokalni direktorij. Kot izhod vrne datoteko.
```kotlin
suspend fun downloadLatestGERKFiles(url: String): File {
    val client = HttpClient(CIO) {
        install(HttpTimeout) {
            requestTimeoutMillis = 600000
            connectTimeoutMillis = 600000
            socketTimeoutMillis = 600000
        }
    }
    val file = File.createTempFile("GERKDATA", "index")

    client.prepareGet(url).execute { httpResponse ->
        val channel: ByteReadChannel = httpResponse.body()
        while (!channel.isClosedForRead) {
            val packet = channel.readRemaining(DEFAULT_BUFFER_SIZE.toLong())
            while (!packet.isEmpty) {
                val bytes = packet.readBytes()
                file.appendBytes(bytes)
                println("Received ${file.length()} bytes from ${httpResponse.contentLength()}")
            }
        }
        println("A file saved to ${file.path}")
    }

    return file
}
```

#### Iskanje polja po datoteki
Funkcija prejeme longitude in latitude v slovenskem kordinatme sistemu, vrne pa lastnosti polja, če le obstaja.

```kotlin
fun findFeatureByCoordinates(filePath: String, lng: Double, lat: Double, onUpdateText: (String) -> Unit): SimpleFeature? {
    val file = File(filePath)

    val geometryFactory: GeometryFactory = JTSFactoryFinder.getGeometryFactory()
    val point: Point = geometryFactory.createPoint(Coordinate(lng, lat))

    if (!file.exists()) {
        println("File does not exist")
        onUpdateText("Datoteka ne obstaja.")
        return null
    }

    try {
        // Find the data store for the shapefile
        val dataStore = FileDataStoreFinder.getDataStore(file)
        val featureSource: SimpleFeatureSource = dataStore.featureSource

        // Get the feature collection
        val featureCollection = featureSource.features

        // Iterate over the features
        val featureIterator: SimpleFeatureIterator = featureCollection.features()
        while (featureIterator.hasNext()) {
            val feature: SimpleFeature = featureIterator.next()
            val geometry: Geometry = feature.defaultGeometry as Geometry
            if (geometry.contains(point)) {
                println("FOUND")
                onUpdateText("Najdeno je bilo polje: ${feature.defaultGeometry}")
                //featureIterator.close()
                return feature
            }
        }

        // Close the iterator
        featureIterator.close()
    } catch (e: Exception) {
        onUpdateText("Prišlo je do napake")
        e.printStackTrace()
    }
    return null
}
```

### Scraper firm
Podatke screjpamo s spletnih straneh bizi in CompanyWall. Funkciji prejemeta url in vrneta object Company. Za scrapanje podatkov uporabljamo paket scrape.it

```kotlin
fun scrapeCompanyWallPage(urlToScrape: String): Company {
    val company: Company = skrape(BrowserFetcher) { // <--- pass BrowserFetcher to include rendered JS
        request {
            url = urlToScrape
            timeout = 15000
        }
        extractIt<Company> {c ->
            htmlDocument {
                div {
                    withAttribute = "itemtype" to "http://schema.org/Organization"
                    findFirst {
                        // name
                        c.name = text
                    }
                }
                "small" {
                    withAttribute = "itemtype" to "http://schema.org/PostalAddress"
                    findFirst {
                        // address
                        c.address = text.replace(" ,", ",")
                    }
                }
                span {
                    withAttribute = "itemprop" to "vatID"
                    findFirst {
                        // davčna
                        c.taxNumber = text.replace(" ", "")
                    }
                }
                div {
                    withClass = "contact-summary"
                    findFirst {
                        val emailMatch = emailRegex.find(text)
                        if (emailMatch != null) {
                            // email
                            c.email = emailMatch.value
                        }
                    }
                }
                div {
                    withClass = "bank-account-container"
                    findFirst {
                        val ibanMatch = ibanRegex.find(text)
                        if (ibanMatch != null) {
                            // iban
                            c.iban = ibanMatch.value
                        }
                    }
                }
            }
        }
    }

    return company
}

fun scrapeBiziPage(urlToScrape: String): Company {
    val company: Company = skrape(BrowserFetcher) { // <--- pass BrowserFetcher to include rendered JS
        request {
            url = urlToScrape
            timeout = 15000
        }
        extractIt<Company> {c ->
            htmlDocument {
                div {
                    withClass = "b-title"
                    findFirst {
                        // name
                        c.name = text
                    }
                }
                div {
                    withClass = "b-contacts"
                    findFirst {
                        a {
                            withClass = "i-ostalo-lokacija"
                            findFirst {
                                c.address = text
                            }
                        }
                        try {
                            a {
                                withClass = "i-ostalo-telefon"
                                findFirst {
                                    c.phone = text
                                }
                            }
                        } catch (e: Exception) {
                            println("Phone not found")
                        }
                        try {
                            a {
                                withClass = "i-orodja-ovojnice"
                                findFirst {
                                    // email
                                    c.email = text
                                }
                            }
                        } catch (e: Exception) {
                            println("Email not found")
                        }
                    }
                }
                div {
                    withClass = "b-box" and "col-12" and "col-md-6" and "col-xl-4"
                    findFirst {
                        val isTaxpayer = text.contains("Zavezanec za DDV: Da")
                        c.isTaxpayer = isTaxpayer
                        if(isTaxpayer) {
                            val match = "(SI\\d+)".toRegex().find(text)
                            if (match != null) {
                                // davčna
                                c.taxNumber = match.value
                            }
                        }
                    }
                }
                val ibanMatch = ibanRegex.find(text)
                if (ibanMatch != null) {
                    // iban
                    c.iban = ibanMatch.value
                }
            }
        }
    }

    return company
}
```

### Generator podatkov
Za generiranje podatkov uporabljamo kotlin faker z iban addonom.
Fejkamo naslednje podatke:
- Podjetja
- Račune
- Službe

Primer generatorja podjetij:
```kotlin
fun fakeDataCompany(
  quantity: Int,
  selectedOptionTaxpayer: String,
  selectedOptionIssuer: String,
  scope: CoroutineScope,
  setErrorText: (String) -> Unit,
  setErrorTextColor: (Color) -> Unit
) {
  repeat(quantity) {

    var taxpayerStatus = false
    if (selectedOptionTaxpayer == "oboje" || selectedOptionTaxpayer == "ja") {
      if(faker.random.nextBoolean() || selectedOptionTaxpayer == "ja")
        taxpayerStatus = true
    }

    var issuerStatus = false
    if (selectedOptionIssuer == "oboje" || selectedOptionIssuer == "ja") {
      if(faker.random.nextBoolean() || selectedOptionIssuer == "ja")
        issuerStatus = true
    }
    val newCompany: Company
    if (taxpayerStatus) {
      newCompany = Company(
        id = 0,
        name = faker.company.name(),
        address = faker.address.fullAddress(),
        phone = faker.phoneNumber.cellPhone.number(),
        taxNumber = generateTax(),
        iban = Iban.random(CountryCode.SI).toString(),
        email = faker.internet.email(),
        isTaxpayer = true,
        defaultIssuer = issuerStatus,
      )
    } else
      newCompany = Company(
        id = 0,
        name = faker.name.firstName() + " " + faker.name.lastName(),
        address = faker.address.fullAddress(),
        isTaxpayer = false,
        defaultIssuer = issuerStatus,
      )
    println("Company added successfully: $newCompany")

    scope.launch {
      val success = addCompany(newCompany)
      if (success) {
        setErrorText("podjetje uspešno dodano")
        setErrorTextColor(Color.Blue)
        println("Company added successfully: $newCompany")
      } else {
        setErrorText("podjetja ni bilo mogoče dodati")
        setErrorTextColor(Color.Red)
        println("Failed to add Company: $newCompany")
      }
    }
  }
}
```

### CRUD podatkov
Za http request uporabljamo ktor client Za seralizacijo pa kotlin searlizer. Vse modele smo označli z anotacijo @Serializable, kar nam omogoča avtomatsko pretvorbo iz http responsov v modele in enostavno postanje podatkov.

Modeli:
```kotlin
@Serializable
data class Company(
    var name: String = "",
    var address: String = "",
    var phone: String? = null,
    var taxNumber: String? = null,
    var iban: String? = null,
    var email: String? = null,
    var isTaxpayer: Boolean = false,
    var accessToken: String = UUID.randomUUID().toString(),
    var defaultIssuer: Boolean = false
)

@Serializable
data class crsProp(
    val name: String = "urn:ogc:def:crs:EPSG::3794"
)
@Serializable
data class crs(
    val type: String = "name",
    val properties: crsProp = crsProp()
)
@Serializable
data class PlotGeoJsonMultiPolygon (
    val type: String,
    val coordinates: List<List<List<List<Double>>>>,
    val crs: crs = crs()
)

@Serializable
data class PlotGeoJson (
    val type: String = "Polygon",
    val coordinates: List<List<List<Double>>>,
    val crs: crs = crs()
)

@Serializable
data class Plot(
    var title: String = "",
    var note: String = "",
    var boundary: PlotGeoJson? = null,
    var plotNumber: String = "GERK",
    var cadastralMunicipality: Int = -1,
    var archived: Boolean = false,
    var id: Int? = null,
)
```

Primer CRUD-a za podjetja:
```kotlin
@Serializable
data class Company(val id : Int, val name: String, val address: String? = null, val accessToken: String? = null,
                   val phone: String? = null, val taxNumber: String? = null, val iban: String? = null, val email: String? = null,
                   val isTaxpayer: Boolean, val defaultIssuer: Boolean)

suspend fun getAllCompany(): List<Company> {
    val client = getClient()
    val response: HttpResponse = client.get("/companies")
    if (response.status.value in 200..299) {
        val json = Json.parseToJsonElement(response.bodyAsText())
        println(json.toString())
        return Json.decodeFromJsonElement(json.jsonObject["companies"] ?: return emptyList())
    }
    return emptyList()
}


suspend fun deleteCompany(companyId: Int): Boolean {
    val client = getClient()
    val response: HttpResponse = client.delete("/companies/$companyId")
    return response.status.value in 200..299
}

suspend fun getCompanyById(companyId: Int): Company{
    val client = getClient()
    val response: HttpResponse = client.get("/companies/$companyId")
    val jsonElement = Json.parseToJsonElement(response.bodyAsText())
    val companyJson = jsonElement.jsonObject["company"]!!
    return json.decodeFromJsonElement(companyJson)
}

suspend fun editCompany(companyId: Int, company: Company): Boolean{
    var client = getClient()
    val response: HttpResponse = client.put("/companies/$companyId"){
        contentType(ContentType.Application.Json)
        setBody(Json.encodeToJsonElement(company))
    }
    return response.status.value in 200..299
}
suspend fun translate(company: models.Company): http.Company {
    return http.Company(
        id = 0, // Assuming the ID is generated server-side or not needed here
        name = company.name,
        address = company.address,
        accessToken = company.accessToken,
        phone = company.phone,
        taxNumber = company.taxNumber,
        iban = company.iban,
        email = company.email,
        isTaxpayer = company.isTaxpayer,
        defaultIssuer = company.defaultIssuer
    )
}

suspend fun addCompany(company: Company): Boolean {
    val client = getClient()
    val response: HttpResponse = client.post("/companies") {
        contentType(ContentType.Application.Json)
        setBody(Json.encodeToJsonElement(company))
        println(company.toString())
    }
    return response.status.value in 200..299
}
```

### Avtomatski testi
Za avtomatske teste uporabljamo JUnit 5. Teste imamo napisane za login funkcije.
```kotlin
class StoreKtTest {

    @Test
    fun storeLoginInfo() {
        val login = LoginInfo("admin", "dsadsadhsadhasjdak", "localhost")
        storeLoginInfo(login)
        assertTrue(File("loginInfo.json").exists())
    }

    @Test
    fun loadLoginInfoTest() {
        val login = LoginInfo("admin", "dsadsadhsadhasjdak", "localhost")
        storeLoginInfo(login)

        val login2 = loadLoginInfo()

        if (login2 == null)
            assert(true)

        if (login2 != null) {
            assertTrue(login.token == login2.token)
            assertTrue(login.username == login2.username)
            assertTrue(login.hostname == login2.hostname)
        }
    }

    @Test
    fun logOutTest() {
        val login = LoginInfo("admin", "dsadsadhsadhasjdak", "localhost")
        storeLoginInfo(login)

        logOut()
        assertFalse(File("loginInfo.json").exists())
    }
}
```
Na strani GitHub-a imamo napisan action, ki se zažene ob pull requestu in mergu na main in dev branch.
```yml
name: Run tests

on:
  push:
    branches:
      - master
      - dev
  pull_request:
    branches:
      - master
      - dev
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v2

      - name: Setup kotlin
        uses: gradle/actions/setup-gradle@v3

      - name: Make gradlew executable
        run: chmod +x ./gradlew && gradle wrapper

      - name: Build
        run: ./gradlew build

      - name: Run tests
        run: ./gradlew test
```
