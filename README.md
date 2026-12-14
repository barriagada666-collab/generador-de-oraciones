# 🕊️ Generador de Peticiones de Oración

<p align="center">
  <img src="assets/logo.svg" alt="Logo de la aplicación" width="110" />
</p>

[![HTML5](https://img.shields.io/badge/HTML5-e34f26?style=for-the-badge&labelColor=7f1d1d&logo=html5&logoColor=white)](https://github.com/barriagada666-collab) [![Pages](https://img.shields.io/github/actions/workflow/status/barriagada666-collab/generador-de-oraciones/static.yml?branch=main&label=Pages&logo=github&style=for-the-badge&labelColor=4f46e5)](https://github.com/barriagada666-collab/generador-de-oraciones/actions/workflows/static.yml)

Una aplicación web progresiva (PWA) hermosa, responsiva y fácil de usar, diseñada para ayudar a comunidades, iglesias y grupos de intercesión a generar mensajes estructurados de peticiones de oración listos para ser compartidos a través de WhatsApp.

![Captura de pantalla](https://images.unsplash.com/photo-1494548162494-384bba4ab999?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=40)

## ✨ Características Principales

* 📱 **Diseño Responsivo (Mobile-First):** Interfaz moderna y elegante con efecto *Glassmorphism*, optimizada para verse perfecta tanto en computadoras como en dispositivos móviles.
* 📖 **Versículos Bíblicos Dinámicos:** Cuenta con una base de datos interna de **200 versículos** cuidadosamente seleccionados y divididos en 10 categorías (Salud, Familia, Trabajo, Paz Mental, etc.). Se asigna uno aleatorio a cada petición según su categoría.
* 💬 **Redacción Empática y Humana:** El sistema toma los datos del formulario y redacta un mensaje cálido, cercano y respetuoso, evitando que suene como un cuestionario robotizado.
* 📝 **Edición en Modal:** Antes de compartir el mensaje, el usuario puede editar libremente el texto generado en una ventana flotante (*Splash screen*).
* 📲 **Integración con WhatsApp:** Botón de un solo clic para abrir WhatsApp (App móvil o Web) con el texto pre-cargado.
* 📋 **Copiar al Portapapeles:** Botón inteligente para copiar el texto con confirmación visual.
* 🚀 **Lista para PWA:** Incluye un Service Worker (`sw.js`) y un Manifiesto Web (`manifest.json`) que permiten instalar la aplicación nativamente en celulares Android e iOS.
* 🛡️ **Segura y Sin Publicidad:** Bloqueo nativo contra pop-ups de terceros y anuncios, garantizando una experiencia limpia.

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica.
* **CSS3:** Flexbox, variables nativas, animaciones y Media Queries.
* **Vanilla JavaScript (ES6):** Lógica de generación, aleatorización de arrays y manipulación del DOM (Sin frameworks pesados).
* **Librerías externas:**
  * [Google Fonts](https://fonts.google.com/) (Poppins & Merriweather).
  * [FontAwesome 6](https://fontawesome.com/) (Iconografía vectorial).

## 📂 Estructura del Proyecto

```text
/
├── index.html       # Interfaz principal, estilos y lógica JS en línea
├── manifest.json    # Archivo de configuración PWA para instalación móvil
├── sw.js            # Service Worker para caché básico offline
└── README.md        # Documentación del proyecto
