Dame la estructura para definiar esta informacion en el proyecto, y explicame para hacer lo de las fuentes

Sistema visual
Declara la paleta como variables CSS. Usa los valores de esta tabla para las
superficies y controles principales. Puedes añadir colores a los gradientes y a
las portadas de proyecto.
Variable Diurno Oscuro Uso
--bg #FBF3EC #150F20 Fondo de página
--surface #FFFAF6 #21172C Tarjetas, formulario, encabezado y pie
--tint #F2E6E9 #1C1427 Fondo alterno de sección
--text #27192C #FFF2EA Títulos y texto principal
--muted #604D61 #D5C4D5 Descripciones y ayuda de campos
--line #DECBD4 #45334D Separadores y bordes de tarjetas
--control #9B7C94 #917C97 Bordes de campos y acciones secundarias
--accent #922055 #FFABD0 Texto destacado y enlaces
--mint #165E59 #8AECE3 Íconos y detalles
--action-bg #922055 #FFABD0 Fondo del botón principal
--action-text #FFF9F5 #311629 Texto del botón principal
--focus #6D1769 #8AECE3 Indicador de foco
--invalid #A32044 #FF9BA7 Borde del campo inválido
Tipografía y componentes
Usa Barlow Condensed de Google Fonts en los títulos (pesos 700 y 800). Usa Georgia en cursiva para
el fragmento destacado del titular. Los párrafos y controles usan la tipografía del sistema, con un
tamaño base de 16 px

RESPUESTA: 

Perfecto. Con estas especificaciones vamos a construir el sistema visual de tu proyecto. Te voy a organizar las variables para que puedas trabajar con Tailwind CSS y CSS tradicional sin duplicar configuraciones.

Hay algo importante: tu proyecto tendrá **dos temas visuales: Diurno y Oscuro**. Vamos a utilizar variables CSS para cambiar automáticamente los colores según el tema seleccionado.

## 1. Estructura de archivos

```text
mi-proyecto/
│
├── index.html
│
├── css/
│   └── styles.css
│
├── js/
│   └── script.js
│
└── assets/
    └── img/
```

## 2. Configuración de Google Fonts

En tu `index.html`, dentro de `<head>`, agrega:

```html
<!-- Google Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700;800&display=swap" rel="stylesheet">

<!-- Tailwind CSS -->
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>

<!-- CSS personalizado -->
<link rel="stylesheet" href="./css/styles.css">
```

**¿Por qué solamente Barlow Condensed?**

Porque las especificaciones indican:

- Barlow Condensed: títulos, pesos 700 y 800.
- Georgia: fragmentos destacados en cursiva.
- Tipografía del sistema: párrafos y controles.

Georgia y las fuentes del sistema no necesitan descargarse.

## 3. Variables CSS: paleta completa

En tu archivo `css/styles.css`, coloca lo siguiente:

```css
/* =========================================
   SISTEMA VISUAL - VARIABLES GLOBALES
========================================= */

:root {

    /* COLORES - TEMA DIURNO */

    --bg: #FBF3EC;
    --surface: #FFFAF6;
    --tint: #F2E6E9;

    --text: #27192C;
    --muted: #604D61;
    --line: #DECBD4;

    --control: #9B7C94;
    --accent: #922055;
    --mint: #165E59;

    --action-bg: #922055;
    --action-text: #FFF9F5;

    --focus: #6D1769;
    --invalid: #A32044;


    /* TIPOGRAFÍA */

    --font-heading: 'Barlow Condensed', sans-serif;
    --font-body: system-ui, sans-serif;
    --font-highlight: Georgia, serif;


    /* TAMAÑOS */

    --font-size-base: 16px;


    /* COMPONENTES */

    --border-radius: 12px;

}


/* =========================================
   TEMA OSCURO
========================================= */

.dark {

    --bg: #150F20;
    --surface: #21172C;
    --tint: #1C1427;

    --text: #FFF2EA;
    --muted: #D5C4D5;
    --line: #45334D;

    --control: #917C97;
    --accent: #FFABD0;
    --mint: #8AECE3;

    --action-bg: #FFABD0;
    --action-text: #311629;

    --focus: #8AECE3;
    --invalid: #FF9BA7;

}
```

### ¿Qué estamos haciendo aquí?

Primero declaramos los colores diurnos en `:root`.

Después utilizamos `.dark` para sobrescribir esas mismas variables.

Por ejemplo:

```css
--bg: #FBF3EC;
```

En modo diurno.

```css
--bg: #150F20;
```

En modo oscuro.

Lo interesante es que **no necesitas cambiar los estilos de tus componentes**. Solamente cambia la clase `dark` del elemento raíz.

## 4. Estilos generales

Debajo de las variables agrega:

```css
/* =========================================
   ESTILOS GENERALES
========================================= */

body {
    background-color: var(--bg);
    color: var(--text);

    font-family: var(--font-body);
    font-size: var(--font-size-base);

    transition: background-color 0.3s ease, color 0.3s ease;
}


/* TÍTULOS */

h1, h2, h3, h4, h5, h6 {
    font-family: var(--font-heading);
    font-weight: 700;
}


/* TEXTO DESTACADO */

.highlight {
    font-family: var(--font-highlight);
    font-style: italic;
}


/* PÁRRAFOS */

p {
    color: var(--muted);
}


/* BOTÓN PRINCIPAL */

.btn-primary {
    background-color: var(--action-bg);
    color: var(--action-text);
    border: none;
    cursor: pointer;
}


/* ENLACES */

a {
    color: var(--accent);
}
```

## 5. ¿Cómo utilizas las variables con Tailwind?

Aquí viene la parte importante.

Como definimos las variables en CSS, podemos reutilizarlas directamente en las clases de Tailwind.

Por ejemplo:

**Fondo de página:**

```html
<body class="bg-[var(--bg)] text-[var(--text)]">
```

**Tarjeta:**

```html
<div class="bg-[var(--surface)] border border-[var(--line)] rounded-xl p-6">
    <h2 class="text-[var(--text)] font-bold text-2xl">
        Mi proyecto
    </h2>

    <p class="text-[var(--muted)]">
        Descripción del proyecto.
    </p>
</div>
```

**Botón principal:**

```html
<button class="bg-[var(--action-bg)] text-[var(--action-text)] px-6 py-3 rounded-lg">
    Comenzar
</button>
```

Así mantienes toda la identidad visual centralizada.

## 6. ¿Cómo activar el modo oscuro?

Puedes hacerlo agregando o quitando la clase `dark` del elemento `<html>`.

HTML:

```html
<html lang="es" class="dark">
```

Si eliminas `dark`, vuelves al tema diurno.

También puedes hacerlo con JavaScript:

```javascript
const html = document.documentElement;

html.classList.toggle('dark');
```

Esto alterna entre ambos temas.

---

## 7. Resumen de tu sistema visual

Tu archivo `styles.css` tendrá tres responsabilidades:

| Sección | Responsabilidad |
|---|---|
| Variables globales | Colores, tipografías y tamaños |
| Tema oscuro | Sobrescribir los colores del tema diurno |
| Estilos generales | Establecer estilos base y componentes personalizados |

Y utilizarás Tailwind para construir los componentes de tu interfaz.

**Una recomendación adicional:** como estás usando Tailwind 4 mediante CDN, puedes mantener las variables CSS tradicionales como las acabamos de definir. No necesitas configurar `tailwind.config.js`.

Con esto ya tienes una base organizada para comenzar a construir tu interfaz respetando todas las especificaciones del sistema visual.




Prompt:
Dame la estructura inicial del html de este proyecto, revisa bien el archivo para cumplir con cada requerimiento. (ADJUNTE EL ARCHIVO DE LA PRUEBA )