(install package.json: sudo npm init -y)

`'usestrict';`

`// dependencies`

`const express = require ('express');`

`const cors = require ('cors');`

`require ('dotenv').config();`

`const superagent = require ('superagent');`

`const pg = require('pg')`


`// envirornmental variables`

`const app = express();`

`app.use(cors());`

`const PORT = process.env.PORT || 3001;`

`(install dependencies: sudo npm i -S express cors dotenv superagent pg)`

`const client = newpg.Client(process.env.DATABASE_URL);`

`client.on('error', err => console.error(err));`


`// routes`

`app.get('/', request, response) => {`

`response.status(200).send('connected');`
`})`


`// error handlers`

`app.get('*', notFoundHandler);`

`app.use(errorHandler);`

`catch (error) {`

`console.log(error);`

`response.status(500).send('Ruh Roh, we messed up. Sorry.');`

`}`

`}`


`//turn on server`

`client.connect()`

`.then(() => {`

`app.listen(PORT, () => console.log (`turned up on ${PORT}`));`

`})`



in .env
PORT=3000


For PC
DATABASE_URL=postgres://loc<username>:<password>@localhost:5432/NAME-OF-DATABASE