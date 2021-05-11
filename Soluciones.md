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