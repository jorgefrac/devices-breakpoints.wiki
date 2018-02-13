## 📐 ¿Que es una Media Querie?
**Media querie** nos ayuda a adaptar nuestras _hojas de estilo_(**css**) a los diferentes dispositivos por medio de condiciones, que definimos mediante expresiones de rangos.

Su función es muy fácil de entender ya que tienes que declarar tu **Media querie** con alguna condición en base a un dispositivo(s) y si coinciden con el dispositivo del _usuario_, puedes manipular tu _hoja de estilo_(**css**) para dicha necesidad, por ejemplo:

- Cambiar el color.
- Cambiar el tamaño de la fuente.
- Cambiar el tamaño del elemento ancho/alto.
- Ocultar o mostrar contenido. 

**@media:** La etiqueta media nos ayuda a inicializar y declarar nuestra media querie para realizar alguna condición. Existen diferentes tipos de media las cuales podemos aplicar dependiendo del tipo de condición que necesitemos.

Tipos:
* all
* print
* screen
* speech

### ✏️ Sintaxis:

Declaración básica:
```css
// my media querie sintaxis

@media (max-width: 600px) {
  .mysidebar {
    display: none;
  }
}
```

Declaración con operador lógico **_and_**
```css
//ancho mínimo 780 pixeles y ancho máximo 1024 pixeles

@media (min-width: 780px) and (max-width: 1024px){
  ...
}
```
