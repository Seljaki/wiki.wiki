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