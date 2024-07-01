# Čelni del (node server)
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