# React + Vite

## ACTIVIDAD 1

El proyecto My Reactive Farm es una aplicación web para gestionar animales en una granja. Permite agregar animales, verlos en lista y filtrarlos, Está construido con React y estilizado con Tailwind CSS.


 ## Manejo de estado (useState):

Guarda la lista de animales, los filtros seleccionados, el estado de carga y mensajes de error o éxito.

 ## Efectos (useEffect):

Carga inicial de animales desde MockAPI al montar la página.

 ## Consumo de API:

Se usa Axios para obtener y crear animales de manera centralizada en animalsApi.js.

## Formularios y validaciones:

Formularios controlados que verifican que los campos estén completos y correctos antes de enviar.

## Resumen del proyecto:

Permite interactuar con una granja virtual, gestionar animales y aplicar filtros, integrando buenas prácticas de React, manejo de estado, efectos, formularios y estilos modernos.

## Etructura

my-reactive-farm/
├─ src/
│  ├─ main.jsx or index.jsx      
│  ├─ App.jsx                    
│  ├─ assets/                     
│  ├─ components/
│  │  ├─ FarmList.jsx             
│  │  ├─ FarmForm.jsx            
│  │  ├─ FarmCard.jsx             
│  │  └─ Header.jsx / Footer.jsx
│  ├─ hooks/
│  │  └─ useFetch.js               
│  ├─ services/
│  │  └─ api.js                   
│  └─ styles/
│     └─ index.css (Tailwind imports)
├─ index.html
├─ package.json
├─ tailwind.config.js (si usa Tailwind)
├─ vite.config.js
└─ README.md


----------/------------/---------/---------/------------/---------/---------/------------/------

## ACTIVIDAD 2

##  Cuestionario de React

1. Diferencia entre componente presentacional y de página:
    Presentacional: solo muestra datos y recibe props (ej AnimalCard).
    Página: maneja lógica, estado y combina componentes (ej Farm.jsx).

2. Uso de useState:

 animals: guarda la lista de animales.
 loading: controla si la interfaz debe mostrar el loader.

3. Uso de `useEffect`:

 Al montar Farm, se llama getAnimals() para obtener datos.
   Actualiza animals y `loading` según la respuesta de la API.

4. Manejo de loading, error y lista vacía:

 loading = true  muestra Loader.
 loadError  muestra Alert con mensaje de error.
 Lista vacía  se renderiza un mensaje indicando que no hay animales.

5. Formulario controlado:

 Cada campo tiene su valor ligado a useState.
 Cambios en el input actualizan el estado y los errores se manejan internamente.

6. Separar lógica de datos:

 Permite que los componentes sean más limpios y reutilizables.
 Facilita pruebas y mantenimiento.

7. AnimalCard como componente reutilizable:

 Recibe props y se puede usar para mostrar cualquier animal o elemento con estructura similar.

8. Accesibilidad:

 label y htmlFor en inputs.
 aria-invalid y aria-describedby para errores.
 Contraste de colores y soporte dark mode.

9. Antes de agregar funcionalidad nueva

 Definir qué datos afectan la UI.
 Decidir qué estado necesita.
 Determinar dónde vive la lógica (componente vs servicio).

10. Conceptos de React reutilizables:

 useState para manejar estados.
 useEffect para efectos y carga de datos.
 Componentes presentacionales y páginas separadas.
 Formularios controlados y validaciones.

