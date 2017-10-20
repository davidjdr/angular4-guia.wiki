**Uso de módulos y ejemplos de los mismos.**

```javascript
/** 
  archivo casa.class.ts
**/

export class Casa() {
 tipo: string;

 construir() {
 }
}
```

```javascript
/**
  uso de la clase casa, en la importación se puede omitir el .ts
**/
import { Casa } from "./casa.class";

let unaCasa = new Casa();
```
Para importar múltiples elementos sin necesidad de usar múltiples import se puede crear un archivo de importación de la siguiente manera:

```javascript
/**
  archivo en clases/index.ts, se supone que existe en la misma ubicación varios 
  archivos que se desean exportar
**/

export { Casa } from "./casa.class";
export { Carro } from "./carro.class";
export { Jardin } from "./jardin.class";

```

Para usarlo se hace como se describe a continuación:

```javascript
/**
  importación, al incluir clases/index se puede importar dentro de las llaves 
  sólo los elementos deseados o todos usando un "*" (asterisco).
**/

import { Casa, Jardin } from "./clases/index";
```