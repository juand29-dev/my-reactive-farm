# React + Vite

## Antes

 la app mostraba un mensaje o animación de (Cargando…) mientras se obtenían los datos.

## Después del cambio:

 - Ese mensaje ya no aparece
 - La lista de animales se muestra inmediatamente
 - El componente que depende de loading deja de renderizarse al inicio

## que pasa en react ?

React renderiza la interfaz según el valor de los estados.
Al cambiar loading: React vuelve a renderizar el componente, Cambia lo que se muestra en pantalla

En resumen: modificar un estado cambia lo que React decide mostrar en  la pantalla.
