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
