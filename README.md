# Rescate Animal — UI Kit

Biblioteca de componentes visuales reutilizables para el sistema de control de rescates y adopciones animales. Desarrollada con HTML5 y CSS3 puro, sin frameworks ni JavaScript.

## Archivos

- `index.html`: catálogo de componentes y ejemplos de uso.
- `style.css`: variables, estilos base, componentes y reglas adaptables.
- `README.md`: guía de uso.

## Cómo utilizar

Abra `index.html` en un navegador. Para reutilizar la biblioteca en otra página, incluya la hoja de estilos:

```html
<link rel="stylesheet" href="style.css">
```

## Identidad visual

Los colores se definen en `:root`: primario `#166534`, secundario `#334155`, éxito `#15803D`, error `#B91C1C` y advertencia `#92400E`. La tipografía base es Arial y se aplica `box-sizing: border-box` a todos los elementos y pseudoelementos.

## Botones

Combine la clase común `btn` con `btn-primary`, `btn-secondary` o `btn-danger`.

```html
<button type="button" class="btn btn-primary">Registrar rescate</button>
<button type="button" class="btn btn-secondary">Ver detalles</button>
<button type="button" class="btn btn-danger">Eliminar registro</button>
```

Los botones tienen estilos `:hover`, `:focus` y `:active`.

## Formularios

Use `form-group` para agrupar cada etiqueta y campo, y `form-control` para los controles.

```html
<div class="form-group">
  <label for="animal">Nombre del animal</label>
  <input class="form-control" id="animal" name="animal" type="text" required>
</div>
<div class="form-group">
  <label for="tipo">Tipo de animal</label>
  <select class="form-control" id="tipo" name="tipo">
    <option value="perro">Perro</option>
    <option value="gato">Gato</option>
  </select>
</div>
```

## Tarjetas

Utilice `animal-card` y `card-body`. Para agrupar tarjetas, use `card-grid`.

```html
<article class="animal-card">
  <div class="card-body">
    <h3>Luna</h3>
    <p>Perro · Rescatado</p>
    <span class="badge badge-high">Urgencia alta</span>
  </div>
</article>
```

## Alertas y estados

La clase común `badge` se combina con una variante según la urgencia o el estado.

```html
<span class="badge badge-high">Alta</span>
<span class="badge badge-medium">Media</span>
<span class="badge badge-low">Baja</span>
<span class="badge badge-neutral">Rescatado</span>
```

## Accesibilidad y diseño adaptable

- Etiquetas asociadas a los campos y elementos HTML semánticos.
- Foco visible y navegación por teclado mediante Tab.
- Estados acompañados de texto, no solo color.
- Rejillas adaptables mediante media queries y preferencia de movimiento reducido.
- Los datos de animales son ficticios. La página es un catálogo visual y no incluye almacenamiento ni operaciones reales de rescate.

## Pruebas sugeridas

Abra la página, recorra los controles con Tab, pruebe los estados hover, intente enviar el formulario vacío para observar la validación nativa y reduzca el ancho de la ventana para comprobar la adaptación móvil.
