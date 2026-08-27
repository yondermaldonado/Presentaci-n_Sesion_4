# 🎯 Labs CSS — Sesión 4: Selectores y Reglas

Laboratorio de práctica para la **Sesión 4 de CSS**, enfocado en repasar los conceptos básicos de CSS (sintaxis, formas de aplicarlo), los **selectores básicos** (por etiqueta, clase, ID y descendente) y la metodología de nomenclatura **BEM** para componentes.

Proyecto desarrollado con **HTML5 y CSS3** puro, sin frameworks ni JavaScript.

## ✨ Características

- **Encabezado**: título y objetivo del laboratorio.
- **Repaso de la clase anterior**: lista con los puntos clave (qué es CSS, formas de aplicarlo, sintaxis básica, partes de una "card": content, padding, border, margin).
- **Selectores básicos**: lista de los selectores que se deben aprender (por etiqueta, por clase, por ID, descendente), con un botón de ejemplo estilizado con varias clases combinadas (`button`, `button-primary`, `button-large`).
- **Tarjeta de perfil (BEM)**: ejemplo de nomenclatura BEM con `profile-card`, `profile-card__title`, `profile-card__text` y el modificador `profile-card--featured`.
- **Pie de página**: enlaces de ejemplo (recurso externo, descarga de PDF), un botón deshabilitado, un enlace con estado `hover` y un campo de texto con estado `focus`.

## 🛠️ Tecnologías utilizadas

- **HTML5** — estructura semántica del laboratorio.
- **CSS3**:
  - Selectores por etiqueta, clase, ID y descendente.
  - Pseudoclases: `:hover`, `:focus`, `:first-child`, `:last-child`.
  - Metodología **BEM** (Block, Element, Modifier) aplicada a un componente de tarjeta de perfil.
  - Organización de estilos en dos archivos: `layout.css` (estilos generales) y `components.css` (componentes reutilizables).

## 📁 Estructura del proyecto

```
Secion 4/
├── index.html            # Laboratorio de selectores y reglas CSS
└── css/
    ├── layout.css         # Estilos generales (body, tipografía, estados)
    └── components.css     # Componentes: cards, botones, tarjeta de perfil (BEM)
```

## 🚀 Instalación y ejecución

Este proyecto es un archivo estático simple, no requiere backend ni instalación de dependencias.

1. Clona el repositorio:
   ```bash
   git clone https://github.com/yondermaldonado/Presentacion_Sesion_4.git
   cd "Presentacion_Sesion_4/Secion 4"
   ```

2. Abre `index.html` directamente en tu navegador.

## 👤 Autor

Yonder Daniel Maldonado Pabón

## 📄 Licencia

Este proyecto se distribuye con fines educativos. Puedes usarlo y adaptarlo libremente citando la fuente.
