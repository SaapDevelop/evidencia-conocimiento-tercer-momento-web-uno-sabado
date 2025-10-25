# Cuestionario: Asincronismo y Consumo de APIs en JavaScript

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**[ESPACIO PARA TU RESPUESTA 1]**

El **Call Stack** (pila de llamadas) es una estructura de datos que utiliza JavaScript para **llevar el control de las funciones que se están ejecutando**.  
Cada vez que se llama una función, esta se apila (se coloca encima) en el *Call Stack*. Cuando una función termina, se retira (se desapila).  
JavaScript ejecuta las tareas de manera **sincrónica y en un solo hilo**, por eso el *Call Stack* es fundamental para mantener el orden.

**Analogía del mundo real:**  
Imagina una pila de platos. Cada vez que llamas una función, agregas un plato encima. Solo puedes quitar el plato que está arriba (último en entrar, primero en salir). Así funciona el *Call Stack*: si se acumulan demasiados platos sin sacar, la pila se desborda.

Este error ocurre cuando el *Call Stack* se llena debido a **llamadas infinitas o recursión sin condición de salida**. En otras palabras, el programa nunca termina de ejecutar funciones y la pila colapsa.

**Ejemplo:**
```javascript
function infinito() {
  infinito(); // Llamada recursiva sin fin
}

infinito(); // Provoca "Maximum call stack size exceeded"
```
### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.
* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

**[ESPACIO PARA TU RESPUESTA 2]**

Un **callback** es una función que se pasa como argumento a otra función, para que se ejecute **una vez que una tarea haya terminado**.  
En el contexto asíncrono, se usaban para **esperar el resultado de operaciones que tardan un tiempo**, como leer archivos o hacer peticiones a servidores.

**Ejemplo:**
```javascript
function saludar(nombre, callback) {
  console.log("Hola " + nombre);
  callback();
}

saludar("Sergio", () => {
  console.log("Bienvenido al sistema.");
});
```

El **Callback Hell** ocurre cuando se encadenan demasiados callbacks dentro de otros callbacks, formando una pirámide difícil de leer y mantener.

**Ejemplo:**
```javascript
getUser(function(user) {
  getPosts(user.id, function(posts) {
    getComments(posts[0].id, function(comments) {
      getLikes(comments[0].id, function(likes) {
        console.log("Likes:", likes);
      });
    });
  });
});
```

**Problema:**  
- Difícil de leer (estructura en forma de pirámide).  
- Complicado de mantener o depurar.  
- Manejar errores se vuelve confuso.  

Este patrón fue reemplazado por **Promesas** y luego por **async/await**.

### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**[ESPACIO PARA TU RESPUESTA 3]**

Una **API (Application Programming Interface)** es un conjunto de reglas que permite que **dos aplicaciones se comuniquen entre sí**.  
Ejemplo: una app del clima usa una API para pedir información a un servidor meteorológico sin tener que hacer todos los cálculos ella misma.

Una **API REST** (Representational State Transfer) es un tipo de API que sigue principios como:
- Usa **HTTP** para enviar y recibir datos.
- Organiza los recursos con **URLs**.
- Usa métodos como **GET, POST, PUT, DELETE**.
- Devuelve información en **JSON** (normalmente).

Un **Endpoint** es una **ruta específica** dentro de una API que permite acceder a un recurso concreto.

En la URL:  
👉 `https://rickandmortyapi.com/api/character/2`

- El endpoint es: `/api/character/2`  
- Este endpoint devuelve los datos del **personaje con ID 2**, por ejemplo: “Morty Smith”.

Sirven para **probar y consumir APIs** sin necesidad de escribir código.  
Permiten enviar solicitudes (GET, POST, PUT, DELETE), ver respuestas, estados y encabezados, y así verificar que las APIs funcionen correctamente.

| **Rango** | **Propósito General** | **Ejemplo** | **Significado** |
|------------|------------------------|--------------|-----------------|
| **100–199** | Respuestas informativas | `100 Continue` | El servidor recibió la solicitud y el cliente puede continuar. |
| **200–299** | Éxito | `200 OK` | La solicitud fue exitosa y el servidor devolvió la respuesta. |
| **300–399** | Redirecciones | `301 Moved Permanently` | El recurso fue movido a otra URL. |
| **400–499** | Errores del cliente | `404 Not Found` | El recurso solicitado no existe o la URL está mal escrita. |
| **500–599** | Errores del servidor | `500 Internal Server Error` | El servidor falló al procesar la solicitud. |

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[ESPACIO PARA TU RESPUESTA 4]**

Una **Promesa** es un objeto que representa el **resultado eventual (éxito o error)** de una operación asíncrona.

**Estados:**
1. `pending`: la promesa está en proceso.
2. `fulfilled`: la promesa se resolvió correctamente (éxito).
3. `rejected`: ocurrió un error o falla.

Las promesas permiten **encadenar operaciones asíncronas** de forma más clara.  
Los métodos `.then()`, `.catch()` y `.finally()` organizan el flujo:

```javascript
fetch('https://rickandmortyapi.com/api/character/2')
  .then(response => response.json())
  .then(data => console.log(data.name))
  .catch(error => console.error('Error:', error))
  .finally(() => console.log('Petición finalizada'));
```

- `.then()` → se ejecuta si la promesa se cumple.  
- `.catch()` → se ejecuta si la promesa falla.  
- `.finally()` → se ejecuta siempre, sin importar el resultado.

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[ESPACIO PARA TU RESPUESTA 5]**

- `async` marca una función que siempre devuelve una promesa.  
- `await` pausa la ejecución hasta que la promesa se resuelva.

Resuelven el problema de la **legibilidad**, haciendo que el código asíncrono se vea **como si fuera sincrónico**, evitando el uso excesivo de `.then()`.

Significa que **no crean una nueva forma de asincronismo**, sino que son una **forma más simple y legible de usar promesas**.  
Debajo del código, sigue funcionando con `.then()` y `.catch()`.

Reescritura del ejemplo anterior usando `async/await` y `try...catch`:

```javascript
async function obtenerPersonaje() {
  try {
    const respuesta = await fetch('https://rickandmortyapi.com/api/character/2');
    const datos = await respuesta.json();
    console.log('Personaje:', datos.name);
  } catch (error) {
    console.error('Error:', error);
  } finally {
    console.log('Petición finalizada');
  }
}

obtenerPersonaje();
```