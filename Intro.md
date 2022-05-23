# Principales conceptos

## Diferencias entre var, let y const

En JavaScript podemos declarar una variable usando tres palabras reservadas que son `var`, `let` y `const`. 

* `var` es la forma más vieja y no chequea que una variable sea redeclarada por lo evitaremos utilizarla.
* `let` permite declarar una variable y modificar su valor
* `const` permite declarar una variable (constante) cuyo valor no puede cambiar durante el transcurso del script.

Se puede declarar una variable con el mismo nombre que una ya definida si la misma pertenece a otro ámbito (_scope_); por ejemplo dentro de una estructura de control o dentro de una función. 

## Funciones

Podemos declarar funciones como es habitual utilizando la palabra reservada `function` seguida del nombre, la lista de parámetros entre paréntesis y las llaves como vemos a continuación.

```javascript
function sumar(a, b) {
    return a + b
}

let suma = sumar(10, 20)
console.log(suma)
}
```

Sin embargo lo habitual es usar las funciones de flecha que nos permiten reducir el código declarándola por medio de una constante como vemos a continuación:

```javascript
const sumar = (a, b) => {
    return a + b
}

let suma = sumar(10, 20)
console.log(suma)
```

Si el cuerpo de una función de flecha es solo una sentencia, podemos obviar las llaves y el return quedando entonces `const sumar = (a, b) => a + b`. En las funciones en general podemos especificar que si no nos pasan cierto parámetro tome un valor por defecto, que lo indicamos por medio de una asignación en la definición. Por ejemplo `const sumar = (a, b = 1) => a + b`, lo que quiere decir que si la función recibe solo un parámetro, `b` valdrá `1`. 

## Template String

Permite dentro de un String incluir código JavaScript. Para eso el String debe estar entre comillas invertidas ` y el código JavaScript entre ${} como vemos a continuación:

```javascript
const mensaje = (a) => `el número más 1 es ${a + 1}.`

console.log(mensaje(1))
```

## Objetos

Se declaran entre llaves y dentro de las mismas colocamos las distintas propiedades. Además podemos acceder a las propiedades de los objetos por medio de un punto. Podemos incluso agregar propiedades fuera de la definición del objeto asignándole a la nueva propiedad, accedido por punto un valor. Ejemplo:

```javascript
const mascota = {
    nombre: 'Tom',
    edad: 10,
    vivo: true
}

console.log(`El nombre de la mascota es: ${mascota.nombre}`)

mascota.id = 1

console.log(mascota)
```

Otra funcionalidad interesante que tiene JavaScript es la estructuración de objetos. Esto sirve para definir varias variables con datos del objeto. Por ejemplo:

```javascript
const mascota = {
    nombre: 'Tom',
    edad: 10,
    vivo: true,
    hermanos: ['rafiki', 'simba']
}

const {nombre, edad, hermanos} = mascota
console.log(`La mascota ${nombre} de ${edad} años tiene ${hermanos.length} hermanos`)
```

## Fetch API

Proporciona una interfaz JavaScript para acceder y manipular partes del canal HTTP, tales como peticiones y respuestas. También provee un método global `fetch()` que proporciona una forma fácil de obtener recursos de forma asíncrona por la red. En el ejemplo de abajo, por medio de `fetch()` nos traemos de la api de Pokemon todos los pockemones. Como `fetch()` devuelve una promesa, la misma debe tratarse con `.then()` y `catch()`. En primer lugar recibimos el resultado en el parámetro `res` y devolvemos un objeto a partir del json por medio de la función `json()`. El siguiente `then()` lo que hace es recibir el objeto de arriba en el parámetro `data` y por cada uno imprimir en consola el nombre del pokemon. Finalmente, en caso de que ocurra un error en la promesa, imprimimos el mismo cuando es capturado por `catch()`.

```javascript
fetch('https://pokeapi.co/api/v2/pokemon/')
    .then( res => res.json() )
    .then(data => { 
        data.results.forEach(element => { 
            console.log(element.name)
        })
    })
    .catch(error => console.log(error) )
```

En caso de que estemos corriendo el código con node debemos instalar `node-fetch` con `npm install node-fetch`, incluir en el archivo package.json `"type": "module"` y agregar `import fetch from 'node-fetch'`. Luego simplemente lo corremos con `node index.js` o desde Visual Studio Code con `Control` + `Option` + `n`.


## Async Await

La declaración de una función como `async` la define como asíncrona. Por otro lado el `await` lo vamos a poder usar dentro de una función asíncrona. El código de abajo es equivalente al de arriba salvo que este es más legible. 

```javascript
const obtenerPokemones = async () => {
    try {
        const res = await fetch('https://pokeapi.co/api/v2/pokemon/')
        const data = await res.json()
        data.results.forEach(
            element => {
                console.log(element.name)
            }
        )

    } catch (error) {
        console.log(error)
    }
}

obtenerPokemones()
``` 

## Map

La función `map()` crea un nuevo array poblado con los resultados de invocar a la función de flecha pasada como parámetro a cada elemento del array donde se invoca. Por ejemplo `const arrayData = data.results.map(poke => poke.name)` en este caso dado el array de Pokemones lo que hace por cada uno es quedarse con el nombre y devolverlo en un array que llamamos `ArrayData`. Si lo aplicamos al ejemplo que estamos viendo quedaría:

```javascript
const obtenerPokemones = async () => {
    try {
        const res = await fetch('https://pokeapi.co/api/v2/pokemon/')
        const data = await res.json()
        const arrayData = data.results.map(poke => poke.name)
        
        console.log(arrayData)

    } catch (error) {
        console.log(error)
    }
}

obtenerPokemones()
```

## Filter

`filter()` crea un nuevo array con todos los elementos que cumplen con cierta condición. Por ejemplo el elemento cuyo nombre es 'bulbasaur' sería `const arrayData = data.results.filter( poke => poke.name === 'bulbasaur' )`




