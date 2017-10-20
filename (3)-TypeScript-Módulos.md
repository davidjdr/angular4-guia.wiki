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