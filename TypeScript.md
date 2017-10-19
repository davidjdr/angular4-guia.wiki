**¿Qué es TypeScript?**

TypeScript es un metalenguaje, que extiende Javascript incluyendo tipado estático y manejo de clases, entre otras funcionalidades.

**¿Cómo usar TypeScript y utilizar ECMAScript 6?**

Se debe instalar el transpilador de typescript, el cual estará disponible en la línea de comandos bajo el comando "tsc".

**Declaración de variables con "let" y constantes "const"**

"let" es una palabra reservada heredada de ES6 que define una variable con un alcance más restringido que "var", dado por funciones y llaves.

**¿Qué es y para qué sirve el archivo tsconfig.json?**

Archivo creado en el root de un proyecto, permite configurar opciones para el transpilador de typescript ejecutado con el comando "tsc" 

**Uso de los tipos de datos que ofrece TypeScript.**

Se tienen los tipos de datos primitivos (boolean, number, string, ), array (array<number>  para forzar contenido del array, number en este ejemplo), null, undefined, tuplas, enum, any (para cualquier tipo), void  (no recomendado para variables, sólo acepta null o undefined, se usa para especificar retornos).

**Strings de multilinea.**

Se implementa el acento grave <<**`**>> para aperturar y cerrar el contenido, el cual puede ser multilínea, acepta variables (${soyUnaVariable}), expresiones (${1 + 1}) o funciones (${hola()}) encerrando las mismas en ${} 

**Parámetros obligatorios, por defecto y opcionales.**

En parámetros de funcion, con ":" definir tipo de dato:

```javascript
function prueba(mensaje:string) {
}
```

Acepta parámetros por defecto:

```javascript
function prueba(mensaje:string = 'Hola') {
}
```

Y parámetro opcional:

```javascript
function prueba(mensaje:string, otro?:string) {
}
```

**Beneficios de las funciones de flecha.**

Característica de ES6

```javascript
let sinFlecha = function (a) { 
  return a; 
}
```

```javascript
let conFlecha = (a) => { 
return a; 
}
```

Retorna la variable "a" si se omiten las llaves

```javascript
let conFlechaResumida = a => a;
```

Al usar this dentro de una función flecha no se apunta al objeto global, sino al contexto en donde se está declarando la función flecha, siendo este el funcionamiento del modo estricto "use strict"

**Uso y creación de interfaces.**

Typescript mostrará error si se pasa como parámetro a esta función un objeto que no posea la propiedad nombre:

```javascript
function ejemploPropiedad(obj: {nombre:string}) {
	
}
```
En este caso Typescript mostrará el error en tiempo de compilación sino incluimos las propiedades que necesita el objeto:

```javascript
interface InterfazEjemplo {
	nombre: string,
	apellido: string
}

let obj:InterfazEjemplo = {
	nombre: 'Juan',
	apellido: 'Perez'
}

function ejemplo(obj: InterfazEjemplo) {
	
}
```


* Uso de módulos y ejemplos de los mismos.
* Decoradores de clase.
* Entre otros temas importantes para adentrarnos en Angular 2.


Comandos Typescript:

`$ tsc (compilar archivo typescript)`

`$ tsc {filename} -w (compilar y observa cambios en el archivo`

`$ tsc -init (inicializa proyecto Typescript, crea tsconfig.json)`

