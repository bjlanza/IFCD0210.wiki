  * [Conexión básica a MySQL con NodeJS](#conexi-n-b-sica-a-mysql-con-nodejs)
  * [API REST básica NodeJS, Express y MySQL](#api-rest-b-sica-nodejs--express-y-mysql)
  * [Añadir Registro NodeJS MySQL](#a-adir-registro-nodejs-mysql)
  * [Añadir Funcion Procedimiento](#a-adir-funcion-procedimiento)
    + [Ejecutar en MySQL](#ejecutar-en-mysql)
    + [Funcion callSP](#funcion-callsp)
    + [Probar a añadir otro procedimiento almacenado](#probar-a-a-adir-otro-procedimiento-almacenado)
- [APP.JS](#appjs)
  * [articulos.ejs](#articulosejs)
- [APP.JS v2](#appjs-v2)
  * [db.js](#dbjs)
  * [config/dbconfig.js](#config-dbconfigjs)
- [App.js V3](#appjs-v3)
  * [router/articulos.js](#router-articulosjs)

## Conexión básica a MySQL con NodeJS  
``` javascript
//Comandos NPM
// npm init - Crea el fichero package.json
// npm install mysql   - Instalamos la librería

// "Importamos" la librería
let mysql = require('mysql');

// Creamos el objeto conexión
let con = mysql.createConnection({
  host: "localhost",
  user: "focyl",
  password: "focyl",
  database: "tiendaonline"
});

let sql = "SELECT * FROM usuario";

//Iniciamos la conexión
con.connect(function(err) {
  if (err) {
    return console.error('error: ' + err.message);
  }

  console.log('Connected to the MySQL server.');
});

//Cerramos la conexión
con.end(function(err) {
  if (err) {
    return console.log('error:' + err.message);
  }
  console.log('Close the database connection.');
});
```

## API REST básica NodeJS, Express y MySQL  

Ejemplos de https://codeforgeek.com/nodejs-mysql-tutorial/  

***

``` javascript
// Inicializar el proyecto y Crear el fichero package.json
// npm init --y
// Instalar modulos necesarios
// npm install express mysql body-parser --save

const express = require("express");
const app = express();
const mysql = require('mysql');

const pool = mysql.createPool({
    connectionLimit: 10,
    host: "localhost",
    user: "focyl",
    password: "focyl",
    database: "tiendaonline"
});

let sql = 'SELECT * FROM usuario LIMIT 5';

app.get("/",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query(sql, (err, rows) => {
            connection.release(); // return the connection to pool
            if(err) throw err;
            console.log('The data from users table are: \n', rows);
        });
    });
});

app.listen(3000, () => {
    console.log('Server is running at port 3000');
});
```
## Añadir Registro NodeJS MySQL    
``` javascript
const mysql = require('mysql');

const pool = mysql.createPool({
    connectionLimit: 100,
    host: "localhost",
    user: "focyl",
    password: "focyl",
    database: "tiendaonline",
    debug    :  false
});

// add rows in the table

function addRow(data) {
    let insertQuery = 'INSERT INTO ?? (??,??,??,?? ) VALUES (?,?,?,?)';
    let query = mysql.format(insertQuery,["articulo","cod","nombre","pvp", "marca",data.cod,data.nombre,data.pvp,data.marca]);
    pool.query(query,(err, response) => {
        if(err) {
            console.error(err);
            return;
        }
        // rows added
        console.log(response.insertId);
    });
}

// timeout just to avoid firing query before connection happens

setTimeout(() => {
    // call the function
    addRow({
        "cod":"B0002",
        "nombre": "EOS 12D",
        "marca": "Canon",
        "pvp":"588"
    });
},5000);
```
## Añadir Funcion Procedimiento  
### Ejecutar en MySQL
``` sql
DELIMITER $$
 
CREATE PROCEDURE `getAllTodo`()
BEGIN
    SELECT * FROM usuario LIMIT 5;

END$$
DELIMITER ;
```
 
### Funcion callSP   
``` javascript
function callSP(spName) {
    let spQuery = 'CALL ??';
    let query = mysql.format(spQuery,[spName]);
    // CALL `getAllTodo`
    pool.query(query,(err, result) => {
        if(err) {
            console.error(err);
            return;
        }
        // rows from SP
        console.log(result);
    });
}
```
### Probar a añadir otro procedimiento almacenado  

Multitud de consultas en las soluciones  https://sites.google.com/view/fbddocs/sesiones  

T05.003- Número de pedido e identificador, apellidos y nombre del usuario que realiza el pedido, nombre de la localidad y nombre de la provincia del usuario (usando join).  
``` sql
select numpedido,usuario,apellidos,u.nombre nomusu,l.pueblo,p.nombre 
from pedido join usuario u on (usuario=email) 
join localidad l on (l.codm=u.pueblo and l.provincia=u.provincia)
join provincia p on (l.provincia=codp);
```

``` javascript
// Inicializar el proyecto y Crear el fichero package.json
// npm init --y
// Instalar modulos necesarios
// npm install express mysql body-parser --save

const express = require("express");
const app = express();
const mysql = require('mysql');

const pool = mysql.createPool({
    connectionLimit: 100,
    host: "localhost",
    user: "focyl",
    password: "focyl",
    database: "tiendaonline",
    debug    :  false
});

let sql = 'SELECT * FROM usuario LIMIT 5';

app.get("/",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query(sql, (err, rows) => {
            connection.release(); // return the connection to pool
            if(err) throw err;
            console.log('The data from users table are: \n', rows);
        });
    });
});

app.get("/articulos/:id",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query('SELECT * FROM articulo WHERE cod = ?',[req.params.id],(err,rows,fields)=>{  
            if(!err)   
            res.send(rows);  
            else  
                console.log(err);  
              
        })  
    });
}); 

app.listen(3000, () => {
    console.log('Server is running at port 3000');
});
```
# APP.JS
``` javascript
// Inicializar el proyecto y Crear el fichero package.json
// npm init --y
// Instalar modulos necesarios
// npm install express mysql body-parser --save

// Importaciones  
const mysql = require('mysql');
const express = require("express");
const app = express();

//Configuramos el Puerto - Variable de Entorno o si no valor por defecto
const port = process.env.PORT || 3000;
// Motor de plantilla
app.set("view engine", "ejs");
// Directorio de Plantillas / Vistas
app.set("views", __dirname + "/views");
// Directorio de ficheros estáticos
app.use(express.static(__dirname + "/public"));

const pool = mysql.createPool({
    connectionLimit: 100,
    host: "localhost",
    user: "focyl",
    password: "focyl",
    database: "tiendaonline",
    debug    :  false
});

let sql = 'SELECT * FROM usuario LIMIT 5';

app.get("/",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query(sql, (err, rows) => {
            connection.release(); // return the connection to pool
            if(err) throw err;
            console.log('The data from users table are: \n', rows);
        });
    });
});

app.get("/articulos/:id",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query('SELECT * FROM articulo WHERE cod = ?',[req.params.id],(err,rows,fields)=>{  
            if(!err)   
            //res.send(rows);  
            res.render("articulos", {
                rows,
            });
            else  
                console.log(err);                
        })  
    });
}); 

app.listen(port, () => {
    console.log(`El Servidor se está ejecutando en el puerto ${port}`);
});
``` 
## articulos.ejs 
``` html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title><%=rows[0].nombre%></title>
    <!-- CSS only -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">
  </head>

  <body>
    <h1><%=rows[0].nombre%></h1>
    <h2><%=rows[0].marca%></h2>
    <h2><%=rows[0].pvp%></h2>
    <img src="/img/<%=rows[0].urlimagen%>" class="rounded mx-auto d-block img-thumbnail" alt="<%= rows[0].nombre %>" srcset="" width="300px">
<!-- JavaScript Bundle with Popper -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM" crossorigin="anonymous"></script>  
</body>
</html>
```
# APP.JS v2
``` javascript
// Inicializar el proyecto y Crear el fichero package.json
// npm init --y
// Instalar modulos necesarios
// npm install express mysql ejs body-parser --save

// Importaciones  
var path = require("path");
const mysql = require('mysql');
const express = require("express");
const app = express();

// Configurar Pool de conexiones MySQL
const pool = require(path.join(__dirname,'db.js'));

//Configuramos el Puerto - Variable de Entorno o si no valor por defecto
const port = process.env.PORT || 3000;
// Motor de plantilla
app.set("view engine", "ejs");
// Directorio de Plantillas / Vistas
app.set("views", __dirname + "/views");
// Directorio de ficheros estáticos
app.use(express.static(__dirname + "/public"));

// Express > 4.16
// parsear solicitudes de tipo de contenido: application/json
app.use(express.json());

app.use(express.urlencoded({
  extended: true
}));

//Rutas
let sql = 'SELECT * FROM usuario LIMIT 5';

app.get("/",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query(sql, (err, rows) => {
            connection.release(); // return the connection to pool
            if(err) throw err;
            console.log('The data from users table are: \n', rows);
        });
    });
});

//Artículos
app.get("/articulos/:id",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query('SELECT * FROM articulo WHERE cod = ?',[req.params.id],(err,rows,fields)=>{  
            if(!err)   
            res.render("articulos", {
                rows,
            });
            else  
                console.log(err);                
        })  
    });
}); 

//Inicializar el servidor
app.listen(port, () => {
    console.log(`El Servidor se está ejecutando en el puerto ${port}`);
});
```
## db.js
``` javascript
const mysql = require('mysql');
var path = require("path");
const config = require(path.join(__dirname,'./config/dbconfig.js'));

// Create a MySQL pool
const pool = mysql.createPool(config);

// Export the pool
module.exports = pool;
``` 
## config/dbconfig.js  
``` javascript 

const env = process.env;

const config = {
    host: env.DB_HOST || 'localhost',
    user: env.DB_USER || 'focyl',
    password: env.DB_PASSWORD || 'focyl',
    database: env.DB_NAME || 'tiendaonline',
    debug    :  false,
    connectionLimit: env.DB_CONN_LIMIT || 100,
};
  
module.exports = config;
``` 
# App.js V3
``` javascript
// Inicializar el proyecto y Crear el fichero package.json
// npm init --y
// Instalar modulos necesarios
// npm install express mysql ejs body-parser --save

// Importaciones  
var path = require("path");
const express = require("express");
const app = express();

// Configurar Pool de conexiones MySQL
const pool = require(path.join(__dirname,'db.js'));

//Configuramos el Puerto - Variable de Entorno o si no valor por defecto
const port = process.env.PORT || 3000;
// Motor de plantilla
app.set("view engine", "ejs");
// Directorio de Plantillas / Vistas
app.set("views", __dirname + "/views");
// Directorio de ficheros estáticos
app.use(express.static(__dirname + "/public"));

// Express > 4.16
// parsear solicitudes de tipo de contenido: application/json
app.use(express.json());

app.use(express.urlencoded({
  extended: true
}));

//Rutas
// Rutas Web
app.use('/', require('./router/articulos'));

app.get('/', function(req, res, next) {
    res.json({
      data: [
        {
          cita: 'El éxito es ir de fracaso en fracaso sin perder el entusiasmo',
          autor: 'Winston Churchill'
        }
      ],
      meta: {
        page: 1,
        curso: 'Curso Web Focyl'
      }
    });
  });

app.use((req, res, next) => {
    res.status(404).render("404", {
        titulo: "404",
        descripcion: "Título del sitio web"
    })
})


//Inicializar el servidor
app.listen(port, () => {
    console.log(`El Servidor se está ejecutando en el puerto ${port}`);
});
``` 
## router/articulos.js  
``` javascript

const express = require('express');
const router = express.Router();
var path = require("path");
const pool = require(path.join(__dirname,'../db.js'));

//Artículos

router.get("/articulos/",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query(sqlAllArticulo, (err, rows) => {
            connection.release(); // return the connection to pool
            if(err) throw err;
            res.send(rows);  
        });
    });
});

router.get("/articulos/:id",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query('SELECT * FROM articulo WHERE cod = ?',[req.params.id],(err,rows,fields)=>{  
            if(!err)   
            res.render("articulos", {
                rows,
            });
            else  
                console.log(err);                
        })  
    });
}); 

router.delete("/articulos/:id",(req,res) => {
    pool.getConnection((err, connection) => {
        if(err) throw err;
        console.log('connected as id ' + connection.threadId);
        connection.query('DELETE FROM articulo WHERE cod = ?',[req.params.id],(err,rows,fields)=>{  
            if(!err)   
            res.send("Registro borrado satisfactoriamente");  
            else  
                console.log(err);                
        })  
    });
});
 
module.exports = router;
```
Procedimientos
```
BEGIN
    SELECT * FROM articulo;
END


CREATE DEFINER=`root`@`localhost` PROCEDURE `getTop5Usuarios`()
LANGUAGE SQL
NOT DETERMINISTIC
CONTAINS SQL
SQL SECURITY DEFINER
COMMENT ''
BEGIN
    SELECT * FROM usuario LIMIT 5;
END

```
