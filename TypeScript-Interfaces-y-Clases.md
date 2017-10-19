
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
