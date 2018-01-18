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
**Simplificando asignación de parámetros en el constructor de una clase.**

Este código:
```javascript
class Carro () {
  public marca:string;
  
  constructor(marca:string) {
    this.marca = marca; 
  }
}
```
Se puede escribir así:

```javascript

class Carro () {

  constructor(public marca:string) {
  }
}
```
**Decoradores**

Antes del nombre de una clase, se puede colocar @nombreDecador el cual recibirá el constructor de la clase, con la finalidad de realizar alguna acción previa a la construcción de la instancia.

```javascript
function enchular(constructor:Function) {
  let enchulado:boolean = true;
  constructor(enchulado);
}

@enchular
class Carro() {
  constructor(public enchulado:boolean) {
  }

  estaEnchulado() {
    return this.enchulado;
  }
}
```
