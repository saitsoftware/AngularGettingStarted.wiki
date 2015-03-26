### Conceptos
* **controller:** Archivo que contiene el código fuente en JavaScript 
* **view:** Archivo que contiene el código HTML para definir vistas
* **rute:** Definen que el controlador y vista que pertenecen a determinada ruta, esto se define en `app/scripts/app.js`
* **scope:** Variable para pasar datos entre controlador y la vista 


### Sistema de archivos 
![filesystem](http://i.stack.imgur.com/gbQYW.png)

### Generar nueva ruta con controlador y vista
```cmd
yo angular:route myRoute --uri=my/route
```
Genera una nueva ruta /my/rute en `app/scripts/app.js` un controlador en `app/scripts/controllers/myroute.js` y su vista en `app/views/myroute.html`

### Generar un controlador
```cmd
yo angular:controller user
```
`app/scripts/controllers/user.js`
```javascript
angular.module('appName').controller('UserCtrl', function ($scope) {
  // ...
});
```

### Generar una vista 
```cmd
yo angular:view user
```
`app/views/user.html`
```html
<p>This is the myroute view</p>
```

### Otros comandos
```cmd
angular:directive
angular:filter
angular:service
angular:provider
angular:factory
angular:value
angular:constant
angular:decorator
```
