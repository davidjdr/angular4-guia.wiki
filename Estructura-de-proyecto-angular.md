Estructura de proyecto angular:

e2e: pruebas unitarias

node_modules: dependencias

.angular-cli.json: configuración del proyecto

karma.conf.js

package.json

protractor.conf.js

README.md

tsconfig.json

tslint.json

src: código del aplicativo

src/app: componente de entrada y definición de módulos

Archivo app.module.ts:

@NgModule
  declarations: lista de componentes
  imports: modulos importados dentro del componente
  providers: llamado antes servicios, elementos compartidos entre la aplicación
  bootstrap: cual element lanza al principio

assets: recursos estáticos
environments: ambientes con variables correspondientes
