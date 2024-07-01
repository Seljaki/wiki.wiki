# Zaledni del (node server)
## Opis
Server služi kot vmesnik med aplikacijami in vpis/izpis podatkov iz baze podatkov.
## Glavne funkcionalnosti
### JWT zeton
JWT žetone uporavbljamo za avtentikacijo uporabnikov. Žeton je podan v header kot x-auth-token. Z naslednjo funkcijo in s knjižnico jsonwebtoken generiramo ter preverjamo validnost žetonov.

```js
import dotenv from "dotenv";
import jwt from "jsonwebtoken";
dotenv.config()

export function generateJwt(userId, username) {
  const payload = {
    id: userId,
    username: username
  }

  return jwt.sign(payload, process.env.JWT_SECRET, {
    expiresIn: "30d"
  })
}
```

Naslednja funkcija predstavlja middleware za preverjanje validnosti žetonov.

```js
import dotenv from "dotenv";
import jwt from "jsonwebtoken";
dotenv.config()

export async function requiresLogin(req, res, next) {
  try {
    const jwtToken = req.header('x-auth-token')

    if(!jwtToken)
      return res.status(401).json({ message: "Not authorized" })

    const decodedToken = jwt.verify(jwtToken, process.env.JWT_SECRET)

    if (!decodedToken.id) {
      return res
        .status(401)
        .send({ message: 'Token verification failed. Authorization denied.' });
    }

    req.user = decodedToken;
    next();
  } catch (error) {
    console.log(error.message)
    return res.status(401).json({ message: "Not authorized" })
  }
}
```

### GeoQuery & GeoJson
Imamo možnost iskanje polj po "border box-u", kjer podaš vse 4 kordinate, ki predstavljajo škatlo in ti strežnik vrne vse polja v tistem območju v GeoJson zapisu.

```js
export async function getAllPlotsAsGeoJson(req, res) {
  try {
    const { xmin, ymin, xmax, ymax, inputSrid = 3794, outputSrid = 3794 } = req.body 

    // TODO: FIX transform, doesnt accept template literals
    const plots = await sql`SELECT st_asgeojson(ST_Transform(boundary, 4326)) as plot, row_to_json(plots.*) AS "plotDetails" FROM plots 
    ${xmin ? sql`WHERE st_contains(st_transform(st_makeenvelope(${xmin},${ymin},${xmax},${ymax}, ${inputSrid}), 3794), boundary);` : sql``} `;
    const plotsGeoJson = {
      type: "FeatureCollection",
      features: [],
    }

    plots.forEach(p => {
      //console.log(p)
      plotsGeoJson.features.push({ type: "Feature", geometry: JSON.parse(p.plot), properties: p.plotDetails})
    })

    res.status(StatusCodes.OK).json({ plots: plotsGeoJson })
  } catch (err) {
    console.error(err.message)
    res.status(StatusCodes.INTERNAL_SERVER_ERROR).json({ message: err.message})
  }
}
```

### Statistika
Za statistiko uporabljamo napredne SQL proizvedbe, ki uporabljajo podproizvedbe.
```js
async function getProfitPerYear() {
  return sql`WITH invoice_years AS (
    SELECT 
        invoice.id AS invoice_id, 
        DATE_PART('Year', invoice.started) AS joining_year
    FROM 
        invoice
)
SELECT 
    iy.joining_year, 
    COALESCE(SUM(job."totalPrice"), 0) AS "totalIncome",
    (
        SELECT 
            -COALESCE(SUM("jobCost".amount)::REAL, 0) AS "cost" 
        FROM 
            job 
        JOIN 
            "jobCost" ON "jobCost".job_id = job.id
        JOIN 
            invoice AS inv ON job.invoice_id = inv.id
        WHERE 
            DATE_PART('Year', inv.started) = iy.joining_year
    ) AS "costs"
FROM 
    invoice
JOIN 
    job ON job.invoice_id = invoice.id
JOIN 
    invoice_years AS iy ON invoice.id = iy.invoice_id
GROUP BY 
    iy.joining_year;`
}
```
### Avtomatska migracija podatkovne baze
Uporabili smo paket postgres-shift, ki nam omogoča avtomatsko migracijo baze ob prvem zagonu. Migracija deluje tako da gre po vrsti in zažene vsaki index.sql v oštevilčenih direktorijih znotraj db.

```js
import { fileURLToPath } from 'url'
import cp from 'child_process'
import shift from 'postgres-shift'
import sql from "../db.js";
import { createUser } from '../utils/user.js';

async function migrateDatabse() {
  console.log("Migration")
  try {
    shift({
      sql,
      path: fileURLToPath(new URL('migrations', import.meta.url)),
      before: ({
        migration_id,
        name
      }) => {
        console.log('Migrating', migration_id, name)
      },
      after: async () => {

      }
    })
    .then(async () => {
      console.log('Migration finished')
      const users = await sql`SELECT * FROM users`
      if(users.length === 0)
        createUser('admin', 'admin', null).catch(e => console.log(e))
    })
    .catch(err => {
      console.error('Failed', err.message)
      //process.exit(1)
    })
  } catch (error) {
    console.log(error.message)
  }
}

export default migrateDatabse
```

### Kompresija podatkov
Uporabljamo paket compression, da zmanjša velikost vrnjenih podatkov

### Env variables
Za enostavno nastavitev podatkov ob zagonu uporabljamo env variable, ki jih lahko nastaviš ob zagonu dockerja ali z ustvarjanjem .env datoteke.

```js
import postgres from 'postgres'
import dotenv from "dotenv";
dotenv.config();

const sql = postgres({ 
  host: process.env.PG_HOST,
  port: process.env.PG_PORT,
  database: process.env.PG_DB,
  username: process.env.PG_USERNAME,
  password: process.env.PG_PASSWORD
})

export default sql
```
### Ostale glavne funkcunalnosti
CRUD za:
- Podjetja
- Uporabnike
- Stroje
- Servise strojev
- Tip služb
- Račune
- Stroški služb
- Službe

# Čelni del (react spletna stran)
## Opis
Spletna stran je namenjena kot glavni način interakcije in uporabo izdelka. Agro Majster web je spletni uporabniški vmesnik za upravljanje vašega dela na poljih, tako zase kot za druge. Pomaga vam pri spremljanju računov in storitev opreme, hkrati pa nudi informativne grafe o vašem delu.

## Glavne funkcionalnosti
### Prikaz na mapi
Za prikaz zemljevida uporabljamo paket react-leaflet in slovenski WMFS api za katografski prikaz slovenije. 

```js
import { useState } from "react";
import GerkMap from "../components/map/GerkMap"
import MapFieldSelection from "../components/map/MapFieldSelection";
import MapSearchOverlay from "../components/map/MapSearchOverlay";
import MapEditingToggle from "../components/map/MapEditingToggle";
import MapPlotDetailsOverlay from "../components/map/MapPlotDetailsOverlay";

function MapPage() {
  const [isEditing, setIsEditing] = useState(false)

  return (
    <GerkMap isEditing={isEditing}>
      { isEditing && <MapFieldSelection /> }
      { !isEditing &&  <MapPlotDetailsOverlay />}
      <MapEditingToggle checked={isEditing} setChecked={setIsEditing} />
      <MapSearchOverlay />
    </GerkMap>
  )
}

export default MapPage
```
### Iskanje po občinah
Funkcija pokaže dropdown s autocompletom, ki ti sproti išče občine. Za podatke občine uporabljamo WMTS vmesnik od euprave.
```js
function MapSearchOverlay() {
  const [mapSearch, setMapSearch] = useState('')
  const [selectedMunicipality, setSelectedMunicipality] = useState(null)
  const [municipalities, setMunicipalities] = useState([])
  const map = useMap()

  useEffect(() => {
    async function setMan() {
      setMunicipalities(await searchCadastralMunicipalitiesByName(mapSearch))
    }
    setMan()
  }, [mapSearch])

  useEffect(() => {
    if(!selectedMunicipality)
      return
    console.log("Bounds: " + selectedMunicipality.bbox[0], selectedMunicipality.bbox[1])
    map.fitBounds([[selectedMunicipality.bbox[1], selectedMunicipality.bbox[0]], [selectedMunicipality.bbox[3], selectedMunicipality.bbox[2]]])
  }, [selectedMunicipality])

  return (
    <MapOverlay style={{ top: 10, left: 100, padding: 1 }}>
      <Autocomplete
        freeSolo
        onChange={(event, newValue) => {
          let mun = municipalities.find(m => m.properties.NAZIV.toLowerCase() === newValue.toLowerCase())
          if(!mun)
            mun = municipalities.find(m => m.properties.NAZIV.toLowerCase().includes(newValue.toLowerCase()))
          console.log(mun)
          if(mun)
            setSelectedMunicipality(mun)
        }}
        disableClearable
        options={municipalities.map((municipality) => municipality.properties.NAZIV)}
        renderInput={(params) => (
          <TextField
            sx={{width: 400}}
            {...params}
            label="Išči"
            value={mapSearch}
            onChange={(e) => setMapSearch(e.target.value)}   
            InputProps={{
              ...params.InputProps,
              type: 'search',
            }}
          />
        )}
      />
      </MapOverlay>
  )
}
```