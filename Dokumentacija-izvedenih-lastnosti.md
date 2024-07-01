# Zaledni del (node server)
## Opis
Server služi kot vmesnik med aplikacijami in vpis/izpis podatkov iz baze podatkov. Napisan je v node-u in uporablja express in postgres.js. Za delovanje potrebuje delujočo instanco PostgresSQL-a s dodatkom PostGIS.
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
### Iskanje po občinah na zemljevidu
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

Fetch funkcija za pridobitev občin po imenu:
```js
export async function searchCadastralMunicipalitiesByName(name) {
  const data = await fetch(WFS_EUPRAVA_KN, {
    method: 'POST',
    body: `<wfs:GetFeature service="WFS" version="1.1.0" outputFormat="application/json" maxFeatures="20"
    xmlns:wfs="http://www.opengis.net/wfs"
    xmlns:ogc="http://www.opengis.net/ogc"
    xmlns:gml="http://www.opengis.net/gml"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.opengis.net/wfs
                        http://schemas.opengis.net/wfs/1.1.0/wfs.xsd">
    <wfs:Query typeName="SI.GURS.KN:KATASTRSKE_OBCINE" srsName="EPSG:4326">
        <wfs:PropertyName>KO_ID</wfs:PropertyName>
        <wfs:PropertyName>NAZIV</wfs:PropertyName>
        <ogc:Filter>
        <ogc:PropertyIsLike wildCard="%" singleChar="_" escapeChar="\\" matchCase="false">
            <ogc:PropertyName>NAZIV</ogc:PropertyName>
            <ogc:Literal>%${name}%</ogc:Literal>
        </ogc:PropertyIsLike>
        </ogc:Filter>
    </wfs:Query>
    </wfs:GetFeature>`
  })
  const json = await data.json()
  //console.log(json)
  return json.features
}
```

### Dodajanje novih polj
Ko uporabnik preklopi na način dodajanja se vključi naslednja funkcija. Ob desnem kliku na zemljevidu pošljemo lokacijo na zemljevidu na strežnik euprave.

```js
function MapFieldSelection() {
  const [plot, setPlot] = useState(null)
  const [title, setTitle] = useState('')
  const [note, setNote] = useState('')
  const [snackbarState, setSnackbarState] = useState(true)
  const [snackbarMessage, setSnackbarMessage] = useState('')
  const [snackbarSeverity, setSnackbarSeverity] = useState('')

  const userCtx = useContext(UserContext)
  const map = useLeafletRightClick()

  async function getPlot(e) { 
    const transformedCords = transformCordsFromEPSG4326To3794(e.latlng.lng, e.latlng.lat)
    const plotGeoJson = await getPlotForCoordinates(transformedCords[0], transformedCords[1])
    setPlot(plotGeoJson)
    console.log(plotGeoJson)
  }

  async function savePlot(p) {
    p.crs = plot.crs
    console.log(p, title, note)
    if(title.length < 3)
      return
    const { KO_ID, ST_PARCELE } = p.properties
    const res = await fetch(SERVER_URL + '/plots', {
      method: 'POST',
      headers: {
        "Content-Type": "application/json",
        "x-auth-token": userCtx.token
      },
      body: JSON.stringify({
        title: title,
        note: note,
        boundary: p.geometry,
        plotNumber: ST_PARCELE,
        cadastralMunicipality: KO_ID
      })
    })
    if(res.status < 300) {
      setSnackbarSeverity('success')
      setSnackbarMessage('Success')
    } else {
      const data = await res.json()
      setSnackbarSeverity('error')
      setSnackbarMessage(data.message)
    }
    setSnackbarState(true)
  }

  return (
    <>
      <ReactLeafletRightClick onRightClick={getPlot} />
      { plot && plot.features.map(p => <GeoJSON key={p.id} data={p} />) }
      { plot && 
      <MapOverlay style={{ top: 10, right: 10, padding: 1 }}>
        <IconButton onClick={(e) => {e.stopPropagation(); setPlot(null)}}><CloseRoundedIcon fontSize="large" /></IconButton>
        {plot.features.map(p => (
          <Box sx={{ display: "flex", flexDirection: "column", gap: 1 }} key={p.id}>
            <TextField value={title} defaultValue={p.properties.NAZIV} onChange={(e) => {setTitle(e.target.value)}} label="Naziv"/>
            <TextField value={note} onChange={(e) => {setNote(e.target.value)}} label="Opis"/>
            <Typography>ID katarske občine: {p.properties.KO_ID}</Typography>
            <Typography>Št parcele: {p.properties.ST_PARCELE}</Typography>
            <Typography>Površina: {p.properties.POVRSINA} m² / {(p.properties.POVRSINA * 0.0001).toFixed(2)} ha</Typography>
            <Button onClick={() => {savePlot(p)}} variant="contained" sx={{flex: 1}}>Save</Button>
          </Box>
        ))}
      </MapOverlay>}
      <Snackbar open={snackbarState} autoHideDuration={5000} onClose={() => {setSnackbarState(false)}} anchorOrigin={{ vertical: 'bottom', horizontal: 'center' }}>
        <Alert
          onClose={() => {setSnackbarState(false)}}
          severity={snackbarSeverity}
          variant="filled"
          sx={{ width: '100%' }}
        >
          {snackbarMessage}
        </Alert>
      </Snackbar>
    </>
  )
}
```

Funkcija za pridobitev polja
```js
export async function getPlotForCoordinates(lat, long) {
  const data = await fetch(WFS_EUPRAVA_KN + "?" + new URLSearchParams({
    request: "GetFeature",
    version: "2.0.0",
    typeName: "SI.GURS.KN:PARCELE",
    outputFormat: "json",
    CQL_FILTER: `INTERSECTS(GEOM, POINT (${lat} ${long}))`,
    SRSName: "EPSG:4326"
  }))
  return data.json()
}
```

### Prikaz in urejanje shranjenih polj
Ob kliku na polje, se prikaže popup na zemljevidu, kjer ti izpiše podatke polja in ima možnosti brisanja ter urejanja podatkov.
```js
function MapPlotDetailsOverlay() {
  const [plots, setPlots] = useState(null)
  const [editingPlot, setEditingPlot] = useState(null)
  const [selectedPlot, setSelectedPlot] = useState(null)
  const { id, title, note, plotSize, plotNumber, cadastralMunicipality, archived} = selectedPlot ?? {}
  const userCtx = useContext(UserContext)

  async function deletePlot() {
    const data = await fetch(SERVER_URL + `/plots/${id}`, {
      method: 'DELETE',
      headers: {
        "x-auth-token": userCtx.token,
      },
    });
    if (data.status < 300) {
      setPlots({...plots, features: plots.features.filter(p => p.properties.id !== id)})
      setSelectedPlot(null)
      // TODO: doesnt update map
    }
  }

  async function editPlot(plot) {
    console.log(plot)
    const data = await fetch(SERVER_URL + `/plots/${plot.id}`, {
      method: 'PUT',
      headers: {
        "x-auth-token": userCtx.token,
        "Content-Type": "application/json",
      },
      body: JSON.stringify(plot)
    });
    if (data.status < 300) {
      const json = await data.json();
      setPlots({...plots, features: plots.features.map(p => p.properties.id === plot.id ? {...p, properties: json.plot} : p)})
      setEditingPlot(null)
      // TODO: doesnt update map
    }
  }

  return (
    <>
      <DbGeoJson plots={plots} setPlots={setPlots} onFeaturePressed={(feature, plot) => {setSelectedPlot(plot)}} />
      {editingPlot && <EditPlot plot={editingPlot} setPlot={setEditingPlot} onConfirm={() => {editPlot(editingPlot)}} onCancel={() => {setEditingPlot(null)}} />}
      { selectedPlot &&
        <MapOverlay style={{ top: 10, right: 10, padding: 2 }}>
          <IconButton onClick={(e) => {e.stopPropagation(); setSelectedPlot(null)}}><CloseRoundedIcon fontSize="large" /></IconButton>
          <Typography>Naziv: {title}</Typography>
          <Typography>Opomba: {note}</Typography>
          <Typography>Velikost: {plotSize}m²/{(plotSize/10000).toFixed(2)}ha</Typography>
          <Typography>ID: {plotNumber} {cadastralMunicipality}</Typography>
          <Typography>Je arhivirano: {archived ? 'Da' : 'Ne'}</Typography>
          <Box display="flex" flex={1} justifyContent="center">
            <IconButton color="primary" onClick={() => {setEditingPlot(selectedPlot)}}><EditIcon/></IconButton>
            <IconButton color="secondary" onClick={deletePlot} ><DeleteIcon/></IconButton>
          </Box>
        </MapOverlay>
      }
    </>
  )
}
```

### Statistika/grafi
Za priokaz podatkov uporabljamo paket recharts s prilagojenimi značkami in ima vklopljene animacije.

```js
{profitPerJob &&
        <div style={{ display: 'flex', flexFlow:"row",justifyContent: 'center', flex:1, width: "100%" }}>
        <PieChart width={600} height={500}>
          <text x={300} y={40} style={{padding: 1}} textAnchor="middle" dominantBaseline="middle" fontSize="20"
                fontWeight="bold" fill="#fff">
           Prihodek glede na vrsto službe
          </text>
          <Pie
            dataKey="totalIncome"
            data={profitPerJob}
            cx="50%"
            cy="50%"
            outerRadius={150}
            label={renderCustomizedLabel}
          >
            {
              profitPerJob.map((entry, index) => (
                <Cell key={`cell-${index}`} fill={generateGreenShade(index, profitPerJob.length)}/>
              ))
            }
          </Pie>
          <Tooltip formatter={(value) => `${value} €`}/>
        </PieChart>

          {profitPerJob &&
            <BarChart
              width={500}
              height={380}
              data={profitPerJob}
              stackOffset="sign"
              margin={{
                top: 80,
                right: 30,
                left: 20,
                bottom: 5,
              }}
            >
              <text x={250} y={60} textAnchor="middle" dominantBaseline="middle" fontSize="20" fontWeight="bold"
                    fill="#fff">
                Prihodek glede na vrsto službe
              </text>
              <CartesianGrid strokeDasharray="3 3"/>
              <XAxis dataKey="name"/>
              <YAxis/>
              <Tooltip/>
              <Legend/>
              <ReferenceLine y={0} stroke="#fff"/>
              <Bar dataKey="totalIncome" name="Prihodek" fill="#167921" stackId="stack"/>
              <Bar dataKey="costs" name="Stroški" fill="#cc3333" stackId="stack"/>
            </BarChart>
          }
        </div>
          }
```
Za barve imamo napisano fuinkcijo, ki vrne barvo glede na številko bara.
```js
const generateGreenShade = (index, total) => {
    const hue = index % 3 === 0 ? 120 : 60;
    const saturation = 30 + (index / total) * 60
    const lightness = 40 + (index / total) * 60
    return `hsl(${hue}, ${saturation}%, ${lightness}%)`
};
```
### Routing
Za spa routing smo uporabili alternativo react-routerju, wouter. Ker ima enake glavne funkcionalnosti, podoben sintaks in ni potrebe prilagajati kode za vsako nagraditev. Prehod med straneh je animiran s pomočjo react-springa.
```js
function Routes() {
  const [location] = useLocation();
  useEffect(() => {
    const setTitle = () => {
      switch (location) {
        case "/map":
          document.title = "Zemljevid";
          break;
        case "/equipment":
          document.title = "Stroji";
          break;
        case "/":
          document.title = "Statistika";
          break;
        default:
          if (location.startsWith("/job"))
            document.title = "Služba";
          if (location.startsWith("/service"))
            document.title = "Servis";
          else if (location.startsWith("/invoices"))
            document.title = "Račun";
          else if (location.startsWith("/compan"))
            document.title = "Podjetje";
          else if (location.startsWith("/user"))
            document.title = "Uporbanik";
          else
            document.title = "Agro Majster";
      }
    };
    setTitle();
    return () => {
      setTitle();
    };
  }, [location]);

  const transitions = useTransition(location, {
    from: { opacity: 0, transform: 'translate3d(0,100%,0)' },
    enter: { opacity: 1, transform: 'translate3d(0,0,0)' },
    //leave: { opacity: 0, transform: 'translate3d(0,-50%,0)' },
  })

  return transitions((props, item, key) => 
    <a.div key={key} style={{...props, display: 'flex', flex: 1}}>
      <Switch location={item}>
        <Route path="/" component={HomePage}/>
        <Route path="/invoices" component={ListInvoices}/>
        <Route path="/invoices/add" component={AddInvoice}/>
        <Route path="/invoices/edit/:invoiceId" component={EditInvoice}/>
        <Route path="/invoices/:invoiceId" component={DetailedInvocieView}/>
        <Route path="/companies" component={ListCompanies}/>
        <Route path="/company-add" component={AddCompany}/>
        <Route path="/company-edit/:companyId" component={EditCompany}/>
        <Route path="/map" component={MapPage}/>
        <Route path="/users" component={ListUsers}/>
        <Route path="/users/add" component={AddUser}/>
        <Route path="/users/edit/:userId" component={EditUser}/>
        <Route path="/jobTypes" component={JobTypesPage}/>
        <Route path="/equipment" component={EquipmentPage}/>
        <Route path="/service/:equipment_id" component={ServicePage}/>
        <Route component={ErrorPage} />
      </Switch>
    </a.div>
  )
}
```

### Videz in tema
Kot ui knjižnico smo uporabili mui z lastno temo.

Vključitev teme:
```js
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <React.StrictMode>
        <ThemeProvider theme={myTheme}>
            <UserContextProvider>
                <CssBaseline/>
                <App/>
            </UserContextProvider>
        </ThemeProvider>
    </React.StrictMode>
);
```
Tema:
```js
import {createTheme} from '@mui/material/styles';

const myTheme = createTheme({
    palette: {
        mode: 'dark',
        primary: {
            main: '#28b934',
            contrastText: 'rgba(255,255,255,0.87)',
        },
        secondary: {
            main: '#167921',
            contrastText: 'rgba(255,255,255,0.87)',
        },
        success: {
            main: '#00c853',
        },
        custom: {
            hover: '#0E0D0D',
        }
    }
})

export default myTheme;
```
### Lokalizacija
Aplikacija je namenjena za slovenske uporabnike, saj podbira samo API za slovenska polja in slovenski zemljevid, zato je aplikacija povsem zapisana v slovenščiuni in so tudi nekateri paketi nastavljeni na slovenksi lokal, npr. knjižnica za prikaz datumov day.js (```dayjs.locale("sl")```).

### Uporabniški context
Za shranjevanje in globalni dostop za podatkov o prijavi uporabljamo react context in LocalStorage za shrambo podatkov.

```js
import { createContext, useState } from "react";
import { SERVER_URL } from "../constants/http";

const userInfo = { id: 0, username: "", email: ""}

export const UserContext = createContext({
  token: "",
  user: userInfo,
  login: async (username, password) => {},
  logout: async () => {}
})

function UserContextProvider({children}) {
  const [token, setToken] = useState(localStorage.getItem("token"))
  const [user, setUser] = useState(localStorage.getItem("user")? JSON.parse(localStorage.getItem("user")) : userInfo )

  async function login(username, password) {
    const res = await fetch(SERVER_URL + "/auth/login", {
      method: 'POST',
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        username: username,
        password: password
      })
    })
    
    if(res.status === 200) {
      const data = await res.json()
      const { token, user } = data
      setToken(token)
      setUser(user)
      localStorage.setItem("token", token)
      localStorage.setItem("user", JSON.stringify(user))
      return true
    } else {
      return false
    }
  }

  async function logout() {
    setToken(null)
    setUser(userInfo)
    localStorage.clear()
  }

  const value = {
    token: token,
    user: user,
    login: login,
    logout: logout
  }

  return <UserContext.Provider value={value}>{children}</UserContext.Provider>
}

export default UserContextProvider
```

### Dodajanje urejanje in brisanje podatkov
Vsi vmesniki so dokaj podobni naprej si nastavimo state na privzete vrednosti, nato pa pošljemo POST/PUT request na vmesnik v strežniku. Primer ustvarjanje računa:

```js
const AddInvoice = () => {
  const [title, setTitle] = useState('');
  const [note, setNote] = useState('');
  const [started, setStarted] = useState(dayjs().format('YYYY-MM-DD'));
  const [ended, setEnded] = useState(null);
  const [isPaid, setIsPaid] = useState(false);
  const [dueDate, setDueDate] = useState(null);
  const [customerId, setCustomerId] = useState('');
  const [issuerId, setIssuerId] = useState('');
  const [companies, setCompanies] = useState([]);
  const {token} = useContext(UserContext);
  const [location, setLocation] = useLocation();
  const [error, setError] = useState(null);
  const theme = useTheme();

  useEffect(() => {
    const fetchCompanies = async () => {
      try {
        const response = await axios.get(`${SERVER_URL}/companies`, {
          headers: {
            'x-auth-token': token,
          },
        });
        setCompanies(response.data.companies);
      } catch (err) {
        console.error('Error fetching companies:', err);
        setError(err.response ? err.response.data.message : 'An error occurred');
      }
    };

    async function getDefaultIssuer() {
      const data = await fetch(SERVER_URL + `/companies/defaultIssuer`, {
        headers: {
          "x-auth-token": token,
        },
      });
      if (data.status < 300) {
        const json = await data.json();
        if(json.company)
          setIssuerId(json.company.id)
      }
    }
    fetchCompanies();
    getDefaultIssuer()
  }, [token]);

  const handleSubmit = async (e) => {
    e.preventDefault();
    setError(null);

    try {
      const res = await axios.post(`${SERVER_URL}/invoices`,
        {title, note, started, ended, isPaid, dueDate, customer_id: customerId, issuer_id: issuerId},
        {headers: {'x-auth-token': token}}
      );
      
      if(res.status < 300) {
        
        setLocation(`/invoices/${res.data.id}`);
      }
    } catch (err) {
      console.error('Error:', err);
      setError(err.response ? err.response.data.message : 'An error occurred');
    }
  };

  return (
    <Box sx={{
      display: 'flex',
      flex: 1,
      flexDirection: 'column',
      alignItems: 'center',
      mt: 4,
      color: theme.palette.primary.main
    }}>
      <Paper sx={{p: 2}}>
        <Typography variant="h4" sx={{mb: 2, color: theme.palette.primary.main}}>
          Dodaj račun
        </Typography>
        {error && <Typography color="error">{error}</Typography>}
        <Box component="form" onSubmit={handleSubmit} sx={{width: '100%', maxWidth: 400}}>
          <TextField
            label="Naziv"
            variant="outlined"
            required
            fullWidth
            value={title}
            onChange={(e) => setTitle(e.target.value)}
            sx={{mb: 2}}
          />
          <TextField
            label="Opomba"
            variant="outlined"
            fullWidth
            value={note}
            multiline
            onChange={(e) => setNote(e.target.value)}
            sx={{mb: 2}}
          />
          <TextField
            label="Začeto"
            variant="outlined"
            required
            fullWidth
            type="date"
            value={started}
            onChange={(e) => setStarted(e.target.value)}
            sx={{mb: 2, input: {color: theme.palette.primary.main}}}
            InputLabelProps={{shrink: true}}
          />
          <TextField
            label="Končano"
            variant="outlined"
            fullWidth
            type="date"
            value={ended}
            onChange={(e) => setEnded(e.target.value)}
            sx={{mb: 2, input: {color: theme.palette.primary.main}}}
            InputLabelProps={{shrink: true}}
          />
          <TextField
            label="Rok plačila"
            variant="outlined"
            fullWidth
            type="date"
            value={dueDate}
            onChange={(e) => setDueDate(e.target.value)}
            sx={{mb: 2, input: {color: theme.palette.primary.main}}}
            InputLabelProps={{shrink: true}}
          />
          <FormControl fullWidth sx={{mb: 2}}>
            <InputLabel id="customer-label">Stranka</InputLabel>
            <Select
              labelId="customer-label"
              value={customerId}
              onChange={(e) => setCustomerId(e.target.value)}
              label="Stranka"
              required
            >
              {companies.map((company) => (
                <MenuItem key={company.id} value={company.id}>
                  {company.name}
                </MenuItem>
              ))}
            </Select>
          </FormControl>
          <FormControl fullWidth sx={{mb: 2}}>
            <InputLabel id="issuer-label">Izdajatelj</InputLabel>
            <Select
              labelId="issuer-label"
              value={issuerId}
              onChange={(e) => setIssuerId(e.target.value)}
              label="Izdajatelj"
              required
            >
              {companies.map((company) => (
                <MenuItem key={company.id} value={company.id}>
                  {company.name}
                </MenuItem>
              ))}
            </Select>
          </FormControl>
          <Button
            type="submit"
            variant="contained"
            color="primary"
            fullWidth
          >
            Dodaj
          </Button>
        </Box>
      </Paper>
    </Box>
  );
};

export default AddInvoice;
```

### Uporaba slovenskega kordinatnega sistema in pretvorba v globalnega.
Ker vse podatke pridobivljemo in shranjujemo v slovenskem kordinatnem sistemu s kodo EPSG 3794, uporabljamo pakete prj4 in proj4leaflet, da nam omogočita uporabo teh podatkov v react leafetu.  
Prikaz konfiguracije slovenskega CRS-a.
```js
import "proj4leaflet";
import { Proj } from 'leaflet';
import proj4 from "proj4";

export const SLO_CRS = new Proj.CRS("EPSG:3794","+proj=tmerc +lat_0=0 +lon_0=15 +k=0.9999 +x_0=500000 +y_0=-5000000 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs +type=crs",
{
  resolutions: [
    262144, 131072, 65536, 32768, 16384, 8192, 4096, 2048, 1024, 512, 256,
    128, 64, 28, 16, 8, 4, 2, 1, 0.5, 0.25, 0.1
  ],
});

export function transformCordsFromEPSG4326To3794(longitude, latitude) {
  return proj4("EPSG:4326", "EPSG:3794", [longitude, latitude])
}
```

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

# Lasten jezik (TeraPis)
## Opis
TeraPis je jezik, implementiran v kotlin za prikaz polj in dela na tem polju. Izhod jezika je datoteka tipa GeoJSON. Program je napisan v kotlinu in deluje kot intepreter, kjer mu podaš vhodno datoteko (.piss) in pot za izhodno datoteko.
## Glavne funkcionalnosti
### Leksikalni analizator
Leksikalni analizator služi kot prepoznavnik plain texta, ki ga pretvori v zaporedje lexiconov. Lexicon vsebuje vrednost in njegov znak (npr. leksikon: variable, vrednost: "i").Analizator je implementiran kot dictionary vseh ascii znakov ki predstavljajo tranzicije med stanji. Te tranzicije so ustvarjene v init bloku:
```kotlin
 init {
        //SKIP
        setAllTransition(1,0,32,190)
        setAllTransition(190,0,32,190)
        // EOF
        setTransition(1, EOF, 159)
        // NAME- "anything"
        setTransition(1, '"', 2)
        setAllTransition(2,32,126,3)
        setAllTransition(3,32,126,3)
        setTransition(3, '"', 4)
        //REAL
        setTransitionNumberRange(1,5)
        setTransitionNumberRange(5,5)
        setTransition(5, '.', 6)
        setTransitionNumberRange(6,7)
        setTransitionNumberRange(7,7)
...
```
Nato še nastavimo končne simbole, da povemo analizatorju, kdaj naj sprejeme lexicon:
```kotlin
setSymbol(4, Symbol.NAME)
setSymbol(159, Symbol.EOF)
setSymbol(5, Symbol.REAL)
setSymbol(7, Symbol.REAL)
setSymbol(10, Symbol.TIMESTAMP)
...
```

Pred tem še definiramo končne stanja:
```kotlin
override val finalStates = setOf(4,5,7,10,11,12,13,14,15,16,17,18,22,25,30,31,42,48,52,58,62,68,77,82,87,89,90,104,117,124,128,138,149,153,159,163,165,166,167,168,169,170,190)
```

### Sintaktični analizator
Sintaktični analizator bere zaporedje lexiconov in preverje če je validen, po zahtevah jezika. Mi smo ga združili z semantičnim analizatorjem, zato še nam hkrati vrača AST drevo. Analizator sledi zapisani BMF strukturi.
Primer kode:
```kotlin
 fun Statements(): Pair<Boolean, List<Statement>> {
        val statements: MutableList<Statement> = mutableListOf()

        while (currentToken.symbol != Symbol.EOF) {
            val result = Statement()
            statements.add(result.second)
            if (!result.first)
                return Pair(true, statements)
        }

        return Pair(true, statements)
    }

    fun Statement(): Pair<Boolean, Statement> {
        if (currentToken.symbol == Symbol.PLOT) {
            nextToken()
            return PlotDefinition()
        }
        if (currentToken.symbol == Symbol.WORK) {
            nextToken()
            return WorkDefinition()
        }
        if (currentToken.symbol == Symbol.IF) {
            nextToken()
            return If()
        }
        if (currentToken.symbol == Symbol.VARIABLE) {
            val name = currentToken.lexeme;
            nextToken()
            return VariableAssigment(name)
        }
        val functionResult = Function()
        if (functionResult.first) {
            return functionResult
        }
        return Pair(false, EmptyStatement())
    }

    fun PlotDefinition(): Pair<Boolean, PlotDefinitionExpr> {
        if (currentToken.symbol == Symbol.NAME) {
            val plot = Plot(currentToken.lexeme)
            nextToken()
            if (currentToken.symbol == Symbol.LCURLY) {
                nextToken()
                if(PlotBody(plot)) {
                    if (currentToken.symbol == Symbol.RCURLY) {
                        nextToken()
                        return Pair(true, PlotDefinitionExpr(plot))
                    }
                }
            }
        }
        throw IllegalStateException("Encountered invalid token: $currentToken")
    }
```
### Semantični analizator
Naloga semantičnega analizatorja je da iz AST drevesa lexiconov dobi ven pomen programa in izvrši potrebne funkcije, ter vrne rezultat. AST drevo gradimo sproti s preverjanjem sintakse:

```kotlin
 fun Point(): Pair<Boolean, Pair<Expr, Expr>> {
        if (currentToken.symbol == Symbol.POINT) {
            nextToken()
            if (currentToken.symbol == Symbol.LPAREN) {
                nextToken()
                val expr1 = expr()
                if (expr1.first) {
                    if (currentToken.symbol == Symbol.COMMA) {
                        nextToken()
                        val expr2 = expr()
                        if (expr2.first) {
                            if (currentToken.symbol == Symbol.RPAREN) {
                                nextToken()
                                return Pair(true, Pair(expr1.second, expr2.second))
                            }
                        }
                    }
                }
            }
        }
        throw IllegalStateException("Encountered invalid token: $currentToken")
    }
```

Vsaka semantična fukcija je svoj razred, ki podeduje od interface-a Statement ali Expr. Te funkcije morejo vsebovati funkcijo Eval, ki sprejeme okolje in ovrednoti pomen. Primer:

```kotlin
class Assignment(val variableName: String, val expr: Expr): Statement {
    override fun eval(plots: MutableMap<String, Plot>, works: MutableMap<String, Work>, variables: MutableMap<String, Double>) {
        variables[variableName] = expr.eval(variables)
    }
}

class plus(val expr1: Expr, val expr2: Expr): Expr {
    override fun eval(variables: MutableMap<String, Double>): Double {
        return expr1.eval(variables) + expr2.eval(variables)
    }
}

class minus(val expr1: Expr, val expr2: Expr): Expr {
    override fun eval(variables: MutableMap<String, Double>): Double {
        return expr1.eval(variables) - expr2.eval(variables)
    }
}

class times(val expr1: Expr, val expr2: Expr): Expr {
    override fun eval(variables: MutableMap<String, Double>): Double {
        return expr1.eval(variables) * expr2.eval(variables)
    }
}
```

### Avtomatski testi
Testi so napisani za semantičnega in sintaktičnega analizatorja. Vseh testov je 20+. Razdeljeni so na good (veljavno sintakso) in bad (neveljavno sintakso). Napisano imamo GitHub action, ki zažene teste ob mergu in pull requestu na main in dev. Testi delujejo tako da odperejo vse datoteke v podanih drektorijih in preverijo rezultat funkcij.
Primer testa sintaktičnega analizatorja:
```kotlin
class SemanticAnalyzerTest {
    @Test
    fun testGood() {
        val dir = File("semantika_tests/good")
        val files = dir.listFiles()
        for (file in files) {
            println("\nTesting file ${file.name}")
            var result = false
            try {
                result = SyntaxAnalyzer(Scanner(Lexicon, file.inputStream())).parse().first
                println("No error")
            } catch (e: Exception) {
                println("Error")
                println(e)
            }
            println(result)
            assertTrue(true)
            assertTrue(result)
        }

        @Test
        fun testBad() {
            val dir = File("semantika_tests/bad")
            val files = dir.listFiles()
            for (file in files) {
                println("\nTesting file ${file.name}")
                var result = false
                try {
                    result = SyntaxAnalyzer(Scanner(Lexicon, file.inputStream())).parse().first
                    println("No error")
                } catch (e: Exception) {
                    println("Error")
                    println(e)
                }
                println(result)
                assertFalse(result)
            }
        }
    }
}
```

Github action:
```kotlin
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

### Izpis v GeoJSON
Za enostavno uporabo in testiranje smo implementirali privzeti izpis podatkov v GeoJSON-u. Za izpis uporabljamo knjižnico fasterxml json core.

```kotlin
fun convertPlotsAndWorkToGeoJson(plots: List<Plot>, works: List<Work>, outputFile: File = File("output.json")) {
    val featureCollection = FeatureCollection(
        "FeatureCollection",
        features = mutableListOf()
    )

    // Add plots as GeoJSON features
    plots.forEach { plot ->
        val feature = Feature(
            "Feature",
            geometry = createPolygonGeometry(plot.coordinates),
            properties = mapOf(
                "name" to plot.name,
                "type" to plot.type.toString(),
                "area" to plot.area
            )
        )
        featureCollection.features.add(feature)
    }

    // Add works as GeoJSON features (LineString for path)
    works.forEach { work ->
        val feature = Feature(
            "Feature",
            geometry = createLineStringGeometry(work.path),
            properties = mapOf(
                "name" to work.name,
                "action" to work.action,
                "plot" to work.plot,
                "areaCovered" to work.areaCovered,
                "averageSpeed" to work.averageSpeed,
                "efficiency" to work.efficiency
            )
        )
        featureCollection.features.add(feature)
    }

    // Convert FeatureCollection to GeoJSON string
    val mapper = ObjectMapper()

    mapper.writeValue(outputFile, featureCollection)
}
```