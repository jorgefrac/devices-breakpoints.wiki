## Viewport
El **Viewport** de nuestra pantalla se basa en las medidas standars con las cuales son de (**0px** a **1920px**) como el _ancho_ de un dispositivo y de (**0px** a **1080px**) como el _alto_ de un dispositivo.

💻 **Viewport**

(1920px for 1080px)

![image](https://storage.googleapis.com/material-design/publish/material_v_12/assets/0B8olV15J7abPSGFxemFiQVRtb1k/layout-adaptive-breakpoints-01.png)
_Image by Google adaptive breakpoints_

### ¿Como obtener el tamaño de nuestro viewport?

Podemos obtener el **Viewport** o resolución de nuestra pantalla en base al dispositivo que estamos utilizando con la siguiente aplicación.

🕹 Get size the device — [mydevice.io](https://mydevice.io)

## Variables
Nuestras variables para la manipulación de los **breakpoints**, se declaran en nuestro file de `_variables.scss` con los siguientes nombres:

Xs = 576px

Small = 768px

Medium = 1024px

Large = 1440px

Full =  1600px

```scss
/* = Size Breakpoints
-----------------------------------------------------------------------------*/
$screen-xs:			576px  !default;		// -> Extra small (Phone)
$screen-sm:			768px  !default;		// -> Small  (Smartphone)
$screen-md:			1024px !default;		// -> Medium (Laptop and tablets)
$screen-lg:			1440px !default;		// -> Large (Desktops PC)
$screen-full:			1600px !default;		// -> Full (Device full HD)
```

## ¿Que es una Media querie?
Media querie

**@media:** La etiqueta media nos ayuda a inicializar y declarar nuestra media querie para realizar alguna condición. Existen diferentes tipos de media las cuales podemos aplicar dependiendo del tipo de condición que necesitemos.

Tipos:
* all
* print
* screen
* speech

## Sintaxis Breakpoints
Declarando nuestra función para la utilización de medias queries.

```scss

@mixin media($breakpoint...){

}

```
Media querie para dispositivos de tipo 📱**small**
```scss

@if index($breakpoint, xs){
	@media (min-width: 0px) and (max-width: $screen-xs) {
		@content;
	}
}

```

Media querie para dispositivos de tipo 📲**medium**
```scss

@if index($breakpoint, medium){
	@media (min-width: $screen-sm+1) and (max-width: $screen-md) {
		@content;
	}
}

```

Media querie para dispositivos de tipo 💻**large**
```scss

@if index($breakpoint, large){
	@media (min-width: $screen-md+1) and (max-width: $screen-lg) {
		@content;
	}
}

```

Media querie para dispositivos de tipo 🖥**full**
```scss

@if index($breakpoint, full){
	@media (min-width: $screen-lg+1) {
		@content;
	}
}

```

