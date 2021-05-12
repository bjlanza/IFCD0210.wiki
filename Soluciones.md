## Ejercicios HTML
 ### Solución Ejercicio 3 - Receta 
``` html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Quick hummus recipe</title>
  </head>
  <body>
    <h1>Quick hummus recipe</h1>

    <p>This recipe makes quick, tasty hummus, with no messing. 
It has been adapted from a number of different recipes that I have read over the years.</p>

   <p>hummus is a delicious thick paste used heavily in Greek and Middle Eastern dishes. ç
It is very tasty with salad, grilled meats and pitta breads.</p>

    <h2>Ingredients</h2>

    <ul>
      <li>1 can (400g) of chick peas (garbanzo beans)</li>
      <li>175g of tahini</li>
      <li>6 sundried tomatoes</li>
      <li>Half a red pepper</li>
      <li>A pinch of cayenne pepper</li>
      <li>1 clove of garlic</li>
      <li>A dash of olive oil</li>
    </ul>

    <h2>Instructions</h2>

    <ol>
      <li>Remove the skin from the garlic, and chop coarsely.</li>
      <li>Remove all the seeds and stalk from the pepper, and chop coarsely.</li>
      <li>Add all the ingredients into a food processor.</li>
      <li>Process all the ingredients into a paste.</li>
      <li>If you want a coarse "chunky" hummus, process it for a short time.</li>
      <li>If you want a smooth hummus, process it for a longer time.</li>
    </ol>

    <p>For a different flavour, you could try blending in a small measure of lemon and coriander, 
chili pepper, lime and chipotle, harissa and mint, or spinach and feta cheese. Experiment and see what works for you.</p>

    <h2>Storage</h2>

    <p>Refrigerate the finished hummus in a sealed container. You should be able to use it for about a week after you've made it. If it starts to become fizzy, you should definitely discard it.</p>

    <p>hummus is suitable for freezing; you should thaw it and use it within a couple of months.</p>

  </body>
</html>
```

### Solución Ejercicio 4 - Carta de Admisión 
``` html
<!DOCTYPE html>
<html lang="en-US">
  <head>
    <meta charset="utf-8">
    <meta name="author" content="Dr. Eleanor Gaye">
    <title>Awesome science application correspondance</title>
    <style>
      body {
        max-width: 800px;
        margin: 0 auto;
      }

      .sender-column {
        text-align: right;
      }

      h1 {
        font-size: 1.5em;
      }

      h2 {
        font-size: 1.3em;
      }

      p,ul,ol,dl,address {
        font-size: 1.1em;
      }

      p, li, dd, dt, address {
        line-height: 1.5;
      }
    </style>
  </head>
  <body>
    <address class="sender-column">
      <strong>Dr. Eleanor Gaye</strong><br>
      Awesome Science faculty<br>
      University of Awesome<br>
      Bobtown, CA 99999,<br>
      USA<br>
      <strong>Tel</strong>: 123-456-7890<br>
      <strong>Email</strong>: no_reply@example.com
    </address>

    <p class="sender-column"><time datetime="2016-01-20">20 January 2016</time></p>

    <address>
      <strong>Miss Eileen Dover</strong><br>
      4321 Cliff Top Edge<br>
      Dover, CT9 XXX<br>
      UK
    </address>

    <h1>Re: Eileen Dover university application</h1>

    <p>Dear Eileen,</p>

    <p>Thank you for your recent application to join us at the University of Awesome's science faculty to study as part of your <abbr title="Doctor of Philosophy">PhD</abbr> next year. I will answer your questions one by one, in the following sections.</p>

    <h2>Starting dates</h2>

    <p>We are happy to accommodate you starting your study with us at any time, however it would suit us better if you could start at the beginning of a semester; the start dates for each one are as follows:</p>

    <ul>
      <li>First semester: <time datetime="2016-09-09">9 September 2016</time></li>
      <li>Second semester: <time datetime="2017-01-15">15 January 2017</time></li>
      <li>Third semester: <time datetime="2017-05-02">2 May 2017</time></li>
    </ul>

    <p>Please let me know if this is ok, and if so which start date you would prefer.</p>

    <p>You can find more information about <a href="http://www.example.com" title="table of awesome university important dates">important university dates</a> on our website.</p>

    <h2>Subjects of study</h2>

    <p>At the Awesome Science Faculty, we have a pretty open-minded research facility — as long as the subjects fall somewhere in the realm of science and technology. You seem like an intelligent, dedicated researcher, and just the kind of person we'd like to have on our team. Saying that, of the ideas you submitted we were most intrigued by are as follows, in order of priority:</p>

    <ol>
      <li>Turning H<sub>2</sub>O into wine, and the health benefits of Resveratrol (C<sub>14</sub>H<sub>12</sub>O<sub>3</sub>.)</li>
      <li>Measuring the effect on performance of funk bassplayers at temperatures exceeding 30°C (86°F), when the audience size exponentially increases (effect of 3 × 10<sup>3</sup> increasing to 3 × 10<sup>4</sup>.)</li>
      <li><abbr title="HyperText Markup Language">HTML</abbr> and <abbr title="Cascading Style Sheets">CSS</abbr> constructs for representing musical scores.</li>
    </ol>

    <p>So please can you provide more information on each of these subjects, including how long you'd expect the research to take, required staff and other resources, and anything else you think we'd need to know? Thanks.</p>

    <h2>Exotic dance moves</h2>

    <p>Yes, you are right! As part of my post-doctorate work, I <em>did</em> study exotic tribal dances. To answer your question, my favourite dances are as follows, with definitions:</p>

    <dl>
      <dt>Polynesian chicken dance</dt>
      <dd>A little known but <em>very</em> influential dance dating back as far as 300<abbr title="Before Christ">BC</abbr>, a whole village would dance around in a circle like chickens, to encourage their livestock to be "fruitful".</dd>
      <dt>Icelandic brownian shuffle</dt>
      <dd>Before the Icelanders developed fire as a means of getting warm, they used to practice this dance, which involved huddling close together in a circle on the floor, and shuffling their bodies around in imperceptibly tiny, very rapid movements. One of my fellow students used to say that he thought this dance inspired modern styles such as Twerking.</dd>
      <dt>Arctic robot dance</dt>
      <dd>An interesting example of historic misinformation, English explorers in the 1960s believed to have discovered a new dance style characterised by "robotic", stilted movements, being practiced by inhabitants of Northern Alaska and Canada. Later on however it was discovered that they were just moving like this because they were really cold.</dd>
    </dl>

    <p>For more of my research, see my <a href="http://www.example.com" title="Dr Gaye's exotic dance research">exotic dance research page</a>.</p>

    <p>Yours sincerely,</p>

    <p>Dr Eleanor Gaye</p>


    <p>University of Awesome motto: <q>Be awesome to each other.</q> -- <cite>The memoirs of Bill S Preston, <abbr title="Esquire">Esq</abbr></cite></p>
  </body>
</html>
```

# JavaScript  
## Clases  

### Dorian 1

``` javascript
/* 
Crea una clase Libro
La clase libro tendrá título, autor, año y género.
Crea un método que devuelva toda la información del libro
Pide 3 libros y guárdalos en un array
Los libros se introducirán al arrancar el programa pidiendo los datos con prompt.
Validar que los campos no se introduzcan vacíos
Validar que el año sea un número y que tenga 4 dígitos
Validar que el género sea: aventuras, terror o fantasía
Crea una función que muestre todos los libros
Crea una función que muestre los autores ordenados alfabéticamente
Crea una función que pida un género y muestre la información de los libros que pertenezcan a ese género usando un el método que devuelve la información
*/

class Book {
    constructor(title, author, year, gender) {
        this.title = title
        this.author = author
        this.year = year
        this.gender = gender
    }

    getAuthor() {
        return this.author
    }

    getGender() {
        return this.gender
    }

    bookInfo() {
        return `${this.title} es un libro de ${this.gender} escrito por ${this.author} en el año ${this.year}`
    }
}

let books = []

while (books.length < 3) {
    let title = prompt('Introduce el título del libro')
    let author = prompt('Introduce el autor del libro')
    let year = prompt('Introduce el año del libro')
    let gender = prompt('Introduce el género del libro').toLowerCase()

    if (title != '' &&
        author != '' &&
        !isNaN(year) &&
        year.length == 4 &&
        (gender == 'aventura' || gender == 'terror' || gender == 'fantasía')) {

        books.push(new Book(title, author, year, gender))

    }
}

const showAllBooks = () => {
    console.log(books);
}

const showAuthors = () => {
    let authors = []

    for (const book of books) {
        authors.push(book.getAuthor());
    }

    console.log(authors.sort());
}

const showGender = () => {
    const gender = prompt('Introduce el género a buscar')

    for (const book of books) {
        if (book.getGender() == gender) {
            console.log(book.bookInfo())
        }
    }

}

//showAllBooks()
//showAuthors()
showGender()
```
### Ejercicio Clase
``` html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Practica</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <section>
      <h1 id="titdatos">Datos personales</h1>
      <ul>
        <li class="datos" id="datnombre">Borja</li>
        <li class="datos" id="datapellido"></li>
        <li class="datos" id="datedad"></li>
        <li class="datos" id="datciudad"></li>
        <li class="datos" id="datmascota"></li>
      </ul>
    </section>

    <div>
      <ul id="hobbies"></ul>
    </div>

    <div id="libros">
      <p id="librofav"></p>
    </div>

    <script src="scripts.js"></script>
  </body>
</html>

```
``` javascript
console.log("funciona");
//Declaraciones Variables

const hobbies = ["Juegos", "Perros", "Series", "Leer"];

//Declaraciones de elementos
const nombre = document.getElementById("datnombre");
const apellido = document.getElementById("datapellido");
const edad = document.getElementById("datedad");
const ciudad = document.getElementById("datciudad");
const mascota = document.getElementById("datmascota");

const divhobbies = document.getElementById("hobbies");

//Asignaciones elementos
nombre.textContent = "Borja";
apellido.textContent = "Lanza";
edad.textContent = "40";
ciudad.textContent = "León";
mascota.textContent = "Firulais";

//Objetos

const librofav = {
  titulo: "Dune",
  autor: "Frank Herbert",
  paginas: 600,
  genero: "scifi",
  img: "http://ecx.images-amazon.com/images/I/41j2ODGkJDL._AA115_.jpg",
  alreadyRead: true,
};

const plibrofav = document.getElementById("librofav");
plibrofav.innerHTML = `Mi libro favorito es <strong> ${librofav.titulo}</strong> escrito por ${librofav.autor}`;

const portada = document.createElement("img");
portada.src = librofav.img;
plibrofav.appendChild(portada);
//Funciones

const rellenarHobbies = () => {
  const fragment = document.createDocumentFragment();

  for (const hobbie of hobbies) {
    const itemList = document.createElement("LI");
    itemList.textContent = hobbie;
    fragment.appendChild(itemList);
  }
  divhobbies.appendChild(fragment);
};

rellenarHobbies();

```

## Ejercicio Repaso hasta ejercicio 5

``` html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <div id="navegacion">
      <nav>
        <ul class="navegacion">
          <li class="navegacion"><a href="#footer">Pie</a></li>
          <li class="navegacion">
            <a href="http://www.google.es" target="_blank">Google</a>
          </li>
          <li class="navegacion">
            <a href="mailto:bjlanza@gmail.com">Correo</a>
          </li>
          <li class="navegacion"><a href="#">Enlace Vacio</a></li>
        </ul>
      </nav>
    </div>
    <div id="tabla">
      <table class="estilostabla">
        <thead>
          <tr>
            <th colspan="6">Results</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>No</td>
            <td>Competition</td>
            <td>John</td>
            <td>Adam</td>
            <td>Robert</td>
            <td>Paul</td>
          </tr>
          <tr>
            <td>1</td>
            <td>Swimming</td>
            <td>1:30</td>
            <td>2:05</td>
            <td>1:15</td>
            <td>1:41</td>
          </tr>
          <tr>
            <td>2</td>
            <td colspan="5">Running</td>
          </tr>
          <tr>
            <td>3</td>
            <td>Shooting</td>
            <td>70%</td>
            <td>55%</td>
            <td colspan="2">90%</td>
          </tr>
          <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
          </tr>
        </tbody>
      </table>
    </div>

    <div id="form">
      <form action="post">
        <fieldset>
          <legend>Datos Personales</legend>
          <input type="text" name="nombre" id="fname" required /><br />
          <input type="text" name="apellio" id="fsurname" value="Borja" /><br />
          <textarea
            name="areatexto"
            id="fareatext"
            cols="30"
            rows="10"
            autofocus
          ></textarea
          ><br />
          <input type="tel" name="phone" id="fphone" /><br />
          <input type="file" name="fichero" id="ffile" /><br />
          <label for="genero">Sexo</label>
          <input type="radio" name="genero" id="fmasc" value="masculino" />
          <input type="radio" name="genero" id="ffem" value="femenino" />
          <input type="radio" name="genero" id="fother" value="nc" /><br />
        </fieldset>
        <label for="fperro">Perro</label>
        <input type="checkbox" name="mascotas" id="fperro" value="perro" />
        <label for="fgato">Gato</label>
        <input type="checkbox" name="mascotas" id="fgato" value="gato" />
        <input
          type="checkbox"
          name="mascotas"
          id="fotros"
          value="otros"
        /><br />
        <label for="fcoche">Coche</label>
        <select name="coche" id="fcoche">
          <option value="ferrari">Ferrari</option>
          <option value="lamborgini">Lamborgini</option>
          <option value="porsche" selected>Porsche</option></select
        ><br />
        <input type="password" name="password" id="fpass" /><br />
        <input type="submit" value="Enviar" /><br />
      </form>
    </div>
    <div id="multimedia">
      <!-- Me da problemas en Javascript -->
      <!-- <iframe
        width="560"
        height="315"
        src="https://www.youtube.com/embed/U329pKWKqWw"
        title="YouTube video player"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
      ></iframe> -->
    </div>
    <footer id="footer">
      <address>
        <strong>Dirección:</strong> Calle de las Campanillas, 26, <br />
        24008 León, Spain
        <strong> +34 987 87 64 34</strong>
      </address>
    </footer>
    <div id="javascript">
      <ul id="ejercicio4"></ul>

      <button id="button">Funcion 2</button>

      <div id="gallery">
        <div>Item 1</div>
        <div>Item 2</div>
        <div>Item 3</div>
        <div>Item 4</div>
        <div>Item 5</div>
        <div>Item 6</div>
        <div>Item 7</div>
        <div>Item 8</div>
        <div>Item 9</div>
      </div>
    </div>
    <script src="scripts.js"></script>
  </body>
</html>
```  
``` css
* {
  font-family: "Trebuchet MS", "Lucida Sans Unicode", "Lucida Grande",
    "Lucida Sans", Arial, sans-serif;
  color: black;
  padding: 2px;
}
p {
  font-size: 14px;
  color: rgb(111, 0, 255);
}
#especial {
  color: hsl(12, 214, 30);
  text-decoration: underline;
}

h1 h2 {
  color: rgba(34, 0, 234, 0.4);
}
.subrayado {
  color: #ff3434;
  text-decoration: underline;
}
a:link {
  color: darkgreen;
  text-decoration: none;
  font-weight: lighter;
}
a:hover {
  color: rgb(200, 47, 47);
  text-decoration: underline dashed;
  font-weight: bold;
}
a:active {
  color: #ff00ff;
  text-decoration: underline wavy;
}
a:visited {
  color: hsl(51, 100, 50);
}

table.estilostabla {
  border: 1px solid #1c6ea4;
  background-color: #ee4dc6;
  width: 100%;
  text-align: left;
  border-collapse: collapse;
}
table.estilostabla td,
table.estilostabla th {
  border: 1px solid #aaaaaa;
  padding: 3px 2px;
}
table.estilostabla tbody td {
  font-size: 13px;
}
table.estilostabla tr:nth-child(even) {
  background: #f5a3ed;
}
table.estilostabla thead {
  background: #a41197;
  background: -moz-linear-gradient(top, #bb4cb1 0%, #ad28a1 66%, #a41197 100%);
  background: -webkit-linear-gradient(
    top,
    #bb4cb1 0%,
    #ad28a1 66%,
    #a41197 100%
  );
  background: linear-gradient(to bottom, #bb4cb1 0%, #ad28a1 66%, #a41197 100%);
  border-bottom: 2px solid #444444;
}
table.estilostabla thead th {
  font-size: 15px;
  font-weight: bold;
  color: #ffffff;
  border-left: 2px solid #d0e4f5;
}
table.estilostabla thead th:first-child {
  border-left: none;
}

table.estilostabla tfoot td {
  font-size: 14px;
}
table.estilostabla tfoot .links {
  text-align: right;
}
table.estilostabla tfoot .links a {
  display: inline-block;
  background: #1c6ea4;
  color: #ffffff;
  padding: 2px 8px;
  border-radius: 5px;
}

ul.navegacion {
  list-style-type: none;
  margin: 0;
  padding: 0;
  overflow: hidden;
  background-color: #333;
}

li.navegacion {
  float: left;
}

li.navegacion a {
  display: block;
  color: white;
  text-align: center;
  padding: 14px 16px;
  text-decoration: none;
}

/* Change the link color to #111 (black) on hover */
li.navegacion a:hover {
  background-color: #111;
}

input[type="text"] {
  background-color: rgba(255, 255, 255, 0.746);
  background-image: url("searchicon.png");
  background-position: 10px 10px;
  background-repeat: no-repeat;
  padding-left: 10px;
  border: dashed;
}

textarea {
  width: 100%;
  height: 150px;
  padding: 12px 20px;
  box-sizing: border-box;
  border: 2px solid #ccc;
  border-radius: 4px;
  background-color: #f8f8f8;
  resize: none;
}
.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-gap: 10px;
}

.gallery__item {
  display: flex;
  justify-content: center;
  align-items: center;
  border: 1px solid black;
  cursor: pointer;
}

.red {
  background: red;
}


```  
``` Javascript
//Ejercicio 1
console.log("Hola Mundo");

const divJS = document.getElementById("javascript");

// Ejercicio 2
const concatenarStrings = (cadena1, cadena2) => {
  let mensaje = "";
  mensaje = cadena1 + " " + cadena2;
  console.log(mensaje.toLowerCase());
};

concatenarStrings("Hola", "Mundo");

// Ejercicio 3
const compararNumeros = () => {
  let num1 = parseInt(prompt("Introduce numero1"));
  let num2 = parseInt(prompt("Introduce numero2"));

  if (num1 === num2) {
    alert(`${num1} es igual a ${num2}`);
  } else if (num1 > num2) {
    alert(`${num1} es mayor que ${num2}`);
  } else {
    alert(`${num1} es menor que ${num2}`);
  }
};

// Ejercicio 4

const rellenarUl = () => {
  //Declaro el array con los deportes
  const deportes = ["baloncesto", "tenis", "volleyball", "futbol", "pingpong"];
  // Creo un fragmento para añadir los LI que hago
  const fragment = document.createDocumentFragment();

  //Uso un bucle for porque es un numero limitado de elementos
  //Uso un bucleo for of porque iterar todo el array
  for (const deporte of deportes) {
    //Para cada item creo un LI
    const itemList = document.createElement("LI");
    //Igualo el contenido del LI a al deporte (String) correspondiente
    itemList.textContent = deporte;
    //Añado el LI al Fragmento
    fragment.appendChild(itemList);
  }

  // Obtengo el UL donde voy inserlar los LI
  const ulEjer4 = document.getElementById("ejercicio4");
  //Inserto el fragmento
  ulEjer4.appendChild(fragment);
};

//rellenarUl();

// Ejercicio 5

const rellenarPeliFav = () => {
  const peliculaFav = {
    title: "Baby Driver",
    director: "Mustang",
    year: 1969,
    duration: 145,
    img: "https://www.nacionrex.com/__export/1513982279509/sites/debate/img/2017/12/22/baby_driver_poster.jpg_458947530.jpg",
    genre: "scifi",
  };

  const parrafoPelicula = document.createElement("P");
  parrafoPelicula.innerHTML = `Mi película favorita es <strong>${peliculaFav.title}</strong> cuyo director es <em>${peliculaFav.director}
</em> su duraccion es <span class="pelicula">${peliculaFav.duration}</span><br>
<img src="${peliculaFav.img}" alt="${peliculaFav.title}">
`;

  divJS.appendChild(parrafoPelicula);
};

//rellenarPeliFav();

// Ejercicio 6

class Figura {
  constructor(tipo, altura, anchura) {
    this.tipo = tipo;
    this.altura = altura;
    this.anchura = anchura;
  }

  calcularArea() {
    return this.altura * this.anchura;
  }
  imprimir() {
    return `Soy un ${this.tipo} mi anchura es ${this.anchura} y mi altura es ${this.altura}.`;
  }
}

const rectangulo = new Figura("rectangulo", 12, 48);

const parrafoObjeto = document.createElement("P");

let mensajeObjeto = rectangulo.imprimir();
mensajeObjeto += ` mi area es igual a ${rectangulo.calcularArea()}`;
parrafoObjeto.textContent = mensajeObjeto;

divJS.appendChild(parrafoObjeto);

//Ejercicio 7
const gallery = document.getElementById("gallery");
gallery.addEventListener("click", (e) => {
  e.target.classList.add("red");
});

//Ejercicio 8
const button = document.getElementById("button");

button.addEventListener("click", (e) => {
  compararNumeros();
});

```