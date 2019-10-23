sudo npm init -y makes package json

'usestrict';

// dependencies
const express = require ('express');
const cors = require ('cors');
require ('dotenv').config();
const superagent = require ('superagent');

// envirornmental variables
const app = express();
app.use(cors());
const PORT = process.env.PORT || 3001;
(in terminal: sudo npm i -S express cors dotenv superagent)

// routes

// functions
ex:function handleLocation (request, response) {
      try{
const location = request.query.data;
searchLatToLong(location);
}

catch (error) {
console.log(error);
response.status(500).send('Ruh Roh, we messed up. Sorry.');
}
}

// superagent.get('url that we want to visit')
// .then (response from superagent => {
// responseFromSuperAgent.body
// })
// .catch(console.error)

//turn on server
app.listen(PORT, () => console.log (`turned up on ${PORT}`));
