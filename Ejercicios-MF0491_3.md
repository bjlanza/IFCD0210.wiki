# MF0491_3 CLIENTE  

## UF1841 1  

### Git - GitHub  
#### Ejercicio 1 

Crear un nuevo repositorio llamado **IFCD0210** dentro de vuestra cuenta.  
Iremos trabajando con él, pero actualmente usaremos principalmente la funcionalidad de Wiki.  

Si tenéis dudas, recordad que podemos consultar la documentación propia de GitHub.  
[Crear nuevo repositorio](https://docs.github.com/es/github/creating-cloning-and-archiving-repositories/creating-a-new-repository)

### HTML

#### Ejercicio HTML 1  

Crear un documento HMTL, utilizando las etiquetas vista hasta el momento. 
Incluyendo:  
* Los 6 tipos de encabezados  
* Uno o varios párrafos, probando las diferentes etiquetas para modificar el texto
* Uno de los párrafos debe tener como fondo el color HoneyDew 
* Un poema bien formateado
* Una cita positiva
* Diferentes enlaces con rutas absolutas pero con distintos targets



```html
<html>
<head>
</head>
<body>
</body>
</html>

```

#### Ejercicio HTML 2  

Escoger una etiqueta con atributos, explicar para que se utiliza. Especificar la compatibilidad con los navegadores.
3 Ejemplos de uso.

Nombrar una etiqueta que este desde el origen de HTML. 
Enumerar 3 etiquetas adicionales. Una añadida en la versión 3.x, otra añadida en la versión 4.x y una tercera añadida en la versión 5.x 

#### Ejercicio HTML 3 

Maquetar el siguiente documento HTML para que tenga una estructura semántica según lo visto en clase.  
Recordad con que etiquetas se establece un orden jerárquico y con cuales se enumeran series de elementos. En que casos importa el orden y en cuales no.  
Bonus: Traducir el texto al castellano.  

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Quick hummus recipe</title>
  </head>
  <body>
    Quick hummus recipe

    This recipe makes quick, tasty hummus, with no messing. It has been adapted from a number of different recipes that I have read over the years.

    Hummus is a delicious thick paste used heavily in Greek and Middle Eastern dishes. It is very tasty with salad, grilled meats and pitta breads.

    Ingredients

    1 can (400g) of chick peas (garbanzo beans)
    175g of tahini
    6 sundried tomatoes
    Half a red pepper
    A pinch of cayenne pepper
    1 clove of garlic
    A dash of olive oil

    Instructions

    Remove the skin from the garlic, and chop coarsely
    Remove all the seeds and stalk from the pepper, and chop coarsely
    Add all the ingredients into a food processor
    Process all the ingredients into a paste.
    If you want a coarse "chunky" hummus, process it for a short time
    If you want a smooth hummus, process it for a longer time

    For a different flavour, you could try blending in a small measure of lemon and coriander, chili pepper, lime and chipotle, harissa and mint, or spinach and feta cheese. Experiment and see what works for you.

    Storage

    Refrigerate the finished hummus in a sealed container. You should be able to use it for about a week after you've made it. If it starts to become fizzy, you should definitely discard it.

    Hummus is suitable for freezing; you should thaw it and use it within a couple of months.


  </body>
</html>
```

#### Ejercicio HTML 4 - Práctica de Formatear texto

En este proyecto tu tarea será publicar una carta que debe estar alojada en la intranet de una universidad. La carta es la respuesta de un compañero investigador a un posible estudiante de postgrado en relación a su deseo de trabajar en la universidad.  

```
Dr. Eleanor Gaye
Awesome Science faculty
University of Awesome
Bobtown, CA 99999,
USA
Tel: 123-456-7890
Email: no_reply@example.com

20 January 2016

Miss Eileen Dover
4321 Cliff Top Edge
Dover, CT9 XXX
UK


Re: Eileen Dover university application

Dear Eileen,

Thank you for your recent application to join us at the University of Awesome's science faculty to study as part of your PhD next year. I will answer your questions one by one, in the following sections.

Starting dates

We are happy to accommodate you starting your study with us at any time, however it would suit us better if you could start at the beginning of a semester; the start dates for each one are as follows:

First semester: 9 September 2016
Second semester: 15 January 2017
Third semester: 2 May 2017

Please let me know if this is ok, and if so which start date you would prefer.

You can find more information about important university dates on our website.


Subjects of study

At the Awesome Science Faculty, we have a pretty open-minded research facility — as long as the subjects fall somewhere in the realm of science and technology. You seem like an intelligent, dedicated researcher, and just the kind of person we'd like to have on our team. Saying that, of the ideas you submitted we were most intrigued by are as follows, in order of priority:

Turning H2O into wine, and the health benefits of Resveratrol (C14H12O3.)
Measuring the effect on performance of funk bassplayers at temperatures exceeding 30°C (86°F), when the audience size exponentially increases (effect of 3 × 103 increasing to 3 × 104.)
HTML and CSS constructs for representing musical scores.

So please can you provide more information on each of these subjects, including how long you'd expect the research to take, required staff and other resources, and anything else you think we'd need to know? Thanks.


Exotic dance moves

Yes, you are right! As part of my post-doctorate work, I did study exotic tribal dances. To answer your question, my favourite dances are as follows, with definitions:

Polynesian chicken dance
A little known but very influential dance dating back as far as 300BC, a whole village would dance around in a circle like chickens, to encourage their livestock to be "fruitful".
Icelandic brownian shuffle
Before the Icelanders developed fire as a means of getting warm, they used to practice this dance, which involved huddling close together in a circle on the floor, and shuffling their bodies around in imperceptibly tiny, very rapid movements. One of my fellow students used to say that he thought this dance inspired modern styles such as Twerking.
Arctic robot dance
An interesting example of historic misinformation, English explorers in the 1960s believed to have discovered a new dance style characterized by "robotic", stilted movements, being practiced by inhabitants of Northern Alaska and Canada. Later on however it was discovered that they were just moving like this because they were really cold.

For more of my research, see my exotic dance research page.

Yours sincerely,
Dr Eleanor Gaye

University of Awesome motto: "Be awesome to each other." -- The memoirs of Bill S Preston, Esq
```

Se proporciona la siguiente imagen del resultado a conseguir.  

![Formato de Carta a Completar](https://media.prod.mdn.mozit.cloud/attachments/2016/01/20/12291/8efe2bc52b9cf55af29cbfabfd28d1f8/letter-screengrab.png)

Para ayudar con el formato, se nos proporciona los siguientes estilos. Ya que aún no hemos dado formalmente css.
``` css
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
```

##### Directrices

Semánticas de bloque/estructurales:  

Estructura el documento completo incluyendo los elementos (doctype), html, head y body.  
Incluye los elementos correspondientes de marcado en la carta tales como párrafos y títulos, a excepción de los siguientes. Hay un título principal (la línea que comienza por "Re:") y tres títulos secundarios.  
Las fechas de comienzo de los semestres, las materias y los bailes exóticos deben ser marcados con los correspondientes tipos de lista.  
Colocar las dos direcciones dentro de elementos address. Cada línea de la dirección debe comenzar en una línea nueva, pero no en un párrafo nuevo.    

Semánticas intralínea:  

Los nombres de remitente y destinatario (también "Tel" e "Email") deben ser marcado con importancia (strong).  
Deberás usar los elementos apropiados en las cuatro fechas contenidas en el documento para que puedan ser leidas por los motores de lectura automática.  
La primera dirección y la primera fecha en la carta deben ser asignadas a un atributo de clase llamado "sender-column"; el código CSS lo añadirás posteriormente para que quede bien alineado, como debe ser en un formato de carta clásico.  
Deberás utilizar el elemento apropiado para los cinco acrónimos/abreviaciones contenidos en el texto principal, proporcionándoles las extensiones correspondientes.  
Marca apropiadamente los seis sub/superíndices.  
Los símbolos de los grados, los mayor que y los símbolos de multiplicar deben ser marcados usando las referencias correctas.  
Marca al menos dos palabras en el texto con fuerte importancia/énfasis.  
Hay dos lugares donde deberíamos añadir hyperlinks; añádelos con títulos. Como sitio donde apuntan simplemente usa: http://example.com.  
Marca con el elemento apropiado el lema de la universidad y la cita del autor.  

El encabezamiento del documento:  

El juego de caracteres del documento deberá ser utf-8 usando una etiqueta meta adecuada.  
El autor de la carta debe estar especificado con la etiqueta meta correspondiente.  
El CSS proporcionado deberá estar incluido dentro de la etiqueta adecuada.  

Utiliza el [Validador W3](https://validator.w3.org/#validate_by_input) W3C HTML para validar tu HTML; recibirás puntos de bonificación si se valida.

#### Ejercicio 5
<div class="section" >

<p>Generar el formulario siguiente de acuerdo a los siguientes requisitos</p>
<ul class="simple">
<li><p>Contiene los siguientes <code class="docutils literal notranslate"><span class="pre">checkboxes</span></code>:checkbox con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «asignatura» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «asignaturageografia»  y el texto «Geografía», checkbox con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «asignatura» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «asignaturalengua»  y el texto «Lengua», checkbox con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «asignatura» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «asignaturamatematicas»  y el texto «Matemáticas», checkbox con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «asignatura» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «asignaturahistoria»  y el texto «Historia».</p></li>
<li><p>Hay un <code class="docutils literal notranslate"><span class="pre">textarea</span></code> que mide 8 filas y 56 columnas que lleva dentro el texto «Escriba aquí, por favor»</p></li>
<li><p>Hay los siguientes cuadros de texto:cuadro de texto con el texto «DNI» y el <code class="docutils literal notranslate"><span class="pre">name</span></code> dni, cuadro de texto con el texto «Nombre» y el <code class="docutils literal notranslate"><span class="pre">name</span></code> nombre, cuadro de texto con el texto «Apellidos» y el <code class="docutils literal notranslate"><span class="pre">name</span></code> apellidos, cuadro de texto con el texto «Email» y el <code class="docutils literal notranslate"><span class="pre">name</span></code> email</p></li>
<li><p>Hay un control para indicar la fecha.</p></li>
<li><p>Hay un control para elegir el color.</p></li>
<li><p>Hay un control para indicar la hora.</p></li>
<li><p>Hay una lista desplegable con el <code class="docutils literal notranslate"><span class="pre">name</span></code> «velocidad» y con las siguientes opciones: opción «100 Mbits» con el <code class="docutils literal notranslate"><span class="pre">value</span></code> 100_mbits, opción «1000 Mbits» con el <code class="docutils literal notranslate"><span class="pre">value</span></code> 1000_mbits.</p></li>
<li><p>Contiene los siguientes <code class="docutils literal notranslate"><span class="pre">radiobuttons</span></code>:radio con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «lenguaje» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «lenguajepython»  y el texto «Python», radio con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «lenguaje» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «lenguajehtml»  y el texto «HTML», radio con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «lenguaje» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «lenguajevisual_basic»  y el texto «Visual Basic», radio con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «lenguaje» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «lenguajejava»  y el texto «Java».</p></li>
<li><p>Hay un control para elegir ficheros.</p></li>
<li><p>Contiene los siguientes <code class="docutils literal notranslate"><span class="pre">radiobuttons</span></code>:radio con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «hardware» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «hardwaretarjeta_aceleradora»  y el texto «Tarjeta aceleradora», radio con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «hardware» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «hardwaremonitor_led»  y el texto «Monitor LED», radio con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «hardware» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «hardwaressd»  y el texto «SSD».</p></li>
<li><p>Hay los siguientes cuadros de texto:cuadro de texto con el texto «DNI» y el <code class="docutils literal notranslate"><span class="pre">name</span></code> dni, cuadro de texto con el texto «Nombre» y el <code class="docutils literal notranslate"><span class="pre">name</span></code> nombre, cuadro de texto con el texto «Apellidos» y el <code class="docutils literal notranslate"><span class="pre">name</span></code> apellidos, cuadro de texto con el texto «Telefono» y el <code class="docutils literal notranslate"><span class="pre">name</span></code> telefono</p></li>
<li><p>Hay un control para elegir el color.</p></li>
<li><p>Contiene los siguientes <code class="docutils literal notranslate"><span class="pre">checkboxes</span></code>:checkbox con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «asignatura» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «asignaturamatematicas»  y el texto «Matemáticas», checkbox con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «asignatura» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «asignaturahistoria»  y el texto «Historia», checkbox con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «asignatura» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «asignaturageografia»  y el texto «Geografía», checkbox con el <code class="docutils literal notranslate"><span class="pre">name</span></code>  «asignatura» , <code class="docutils literal notranslate"><span class="pre">value</span></code>  «asignaturalengua»  y el texto «Lengua».</p></li>
<li><p>Hay un control para elegir ficheros.</p></li>
<li><p>Hay un <code class="docutils literal notranslate"><span class="pre">textarea</span></code> que mide 7 filas y 57 columnas que lleva dentro el texto «Escriba aquí, por favor»</p></li>
<li><p>Hay un control para indicar la hora.</p></li>
<li><p>Hay una lista desplegable con el <code class="docutils literal notranslate"><span class="pre">name</span></code> «lenguaje» y con las siguientes opciones: opción «Java» con el <code class="docutils literal notranslate"><span class="pre">value</span></code> java, opción «Python» con el <code class="docutils literal notranslate"><span class="pre">value</span></code> python, opción «HTML» con el <code class="docutils literal notranslate"><span class="pre">value</span></code> html, opción «Visual Basic» con el <code class="docutils literal notranslate"><span class="pre">value</span></code> visual_basic.</p></li>
</ul>

![foto_formulario](https://user-images.githubusercontent.com/4384524/114629248-825d4c00-9cb8-11eb-922e-22df2a2ee764.png)

### XML

#### Ejercicio XML 1
Crear un XML con varias entidades.   
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!---Ejemplo entidad museo---->
<museo>
<nombre>Museo Moderno</nombre>
<contacto>
<direccion>Avda Importante</direccion>
<telefono>987987987</telefono>
<cp>24008</cp>
</contacto>
<coleccion>
<item>
<titulo>Bodegon</titulo>
<tipo>pintura</tipo>
<codigo>pint0011s</codigo>
<descripcion>Ejemplo Renacentista</descripcion>
</item>
</coleccion>

</museo>

```

#### Ejercicio XML 2  

Adaptar el siguiente xml con vuestros datos para añadirlo a un XML común

``` xml
<?xml version="1.0" encoding="UTF-8" ?>

<alumno>
<nombre>Borja</nombre>
<apellido1>Lanza</apellido1>
<apellido2>Lopez</apellido2>
<!--- femenino | masculino | no binario ---->
<sexo>masculino</sexo>
<!---bachillerato | fp | universidad---->
<estudios>universidad</estudios>
<aficiones>
<aficion>Perros</aficion>
<aficion>Peliculas</aficion>
<aficion>Ordenadores</aficion>
</aficiones>
</alumno>

```
### CSS

#### Ejercicio 1  

A partir del código HTML y CSS que se muestra, añadir los selectores
CSS que faltan para aplicar los estilos deseados. Cada regla CSS incluye un
comentario en el que se explica los elementos a los que debe aplicarse:  
``` html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html><head> <meta http-equiv="Content-Type" content="text/html; charset=iso8859-1" />
<title>Ejercicio 1 de selectores</title>
<style type="text/css">
/* Todos los elementos de la pagina */
{ font: 1em/1.3 Arial, Helvetica, sans-serif; }
/* Todos los parrafos de la pagina */
{ color: #555; }
/* Todos los párrafos contenidos en #primero */
{ color: #336699; }
/* Todos los enlaces la pagina */
{ color: #CC3300; }
/* Los elementos "em" contenidos en #primero */
{ background: #FFFFCC; padding: .1em; }
/* Todos los elementos "em" de clase "especial" en toda la pagina */
{ background: #FFCC99; border: 1px solid #FF9900; padding: .1em; }
/* Elementos "span" contenidos en .normal */
{ font-weight: bold; }
</style>
</head>
<body>
<div id="primero">

<p>Lorem ipsum dolor sit amet, <a href="#">consectetuer adipiscing elit</a>.
Praesent blandit nibh at felis. Sed nec diam in dolor vestibulum aliquet. Duis
ullamcorper, nisi non facilisis molestie, <em>lorem sem aliquam nulla</em>, id
lacinia velit mi vestibulum enim.</p>
</div>
<div class="normal">
<p>Phasellus eu velit sed lorem sodales egestas. Ut feugiat. <span><a
href="#">Donec porttitor</a>, magna eu varius luctus,</span> metus massa
tristique massa, in imperdiet est velit vel magna. Phasellus erat. Duis risus.
<a href="#">Maecenas dictum</a>, nibh vitae pellentesque auctor, tellus velit
consectetuer tellus, tempor pretium felis tellus at metus.</p>
<p>Cum sociis natoque <em class="especial">penatibus et magnis</em> dis
parturient montes, nascetur ridiculus mus. Proin aliquam convallis ante.
Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac
turpis egestas. Nunc aliquet. Sed eu metus. Duis justo.</p>
<p>Donec facilisis blandit velit. Vestibulum nisi. Proin volutpat, <em
class="especial">enim id iaculis congue</em>, orci justo ultrices tortor, <a
href="#">quis lacinia eros libero in eros</a>. Sed malesuada dui vel quam.
Integer at eros.</p>
</div>
</body>
</html>
```  