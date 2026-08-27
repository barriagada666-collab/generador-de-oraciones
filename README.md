# 🕊️ Generador de Peticiones de Oración

Una aplicación web progresiva (PWA) hermosa, responsiva y fácil de usar, diseñada para ayudar a comunidades, iglesias y grupos de intercesión a generar mensajes estructurados de peticiones de oración listos para ser compartidos a través de WhatsApp.

![Captura de pantalla](https://images.unsplash.com/photo-1494548162494-384bba4ab999?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80) *(Puedes reemplazar este enlace con una captura real de tu aplicación)*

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
🚀 Instalación y Uso Local
La aplicación no requiere bases de datos externas ni servidores backend complejos. Todo se ejecuta en el lado del cliente (Frontend).

Clonar el repositorio:

Bash
git clone [https://github.com/TU-USUARIO/peticiones-oracion.git](https://github.com/TU-USUARIO/peticiones-oracion.git)
Abrir en el navegador:
Simplemente haz doble clic en el archivo index.html para abrirlo en tu navegador predeterminado (Chrome, Edge, Safari, Firefox).

Para probar la PWA localmente:
Para que el navegador reconozca el Service Worker, debes servir los archivos mediante HTTP/HTTPS (no file://). Puedes usar Live Server en VS Code o Python:

Bash
# Usando Python 3
python -m http.server 8000
Luego visita http://localhost:8000.

📲 ¿Cómo instalarla en el celular (PWA)?
Al estar configurada como Progressive Web App:

Android (Chrome): Abre la web, toca los 3 puntos arriba a la derecha y selecciona "Añadir a la pantalla de inicio" o "Instalar aplicación".

iOS (Safari): Abre la web, toca el botón central de "Compartir" en la barra inferior y elige "Añadir a la pantalla de inicio".

🤝 Contribuciones
¡Las contribuciones son bienvenidas! Si deseas agregar más categorías, expandir la base de datos de versículos o mejorar el diseño:

Haz un Fork del proyecto.

Crea una nueva rama (git checkout -b feature/NuevaCaracteristica).

Haz commit de tus cambios (git commit -m 'Agrega nueva característica').

Haz push a la rama (git push origin feature/NuevaCaracteristica).

Abre un Pull Request.

📄 Licencia
Este proyecto está bajo la Licencia MIT - mira el archivo LICENSE.md para más detalles. (Puedes usarlo, modificarlo y compartirlo libremente para tu comunidad).


### 💡 Un par de consejos para tu GitHub:
1. **Sube una captura de pantalla:** En la línea 6 del código de arriba, hay un enlace a la imagen del atardecer. Lo ideal es que tomes una captura de pantalla de tu formulario desde tu celular, la subas a tu repositorio y cambies ese enlace por el de tu propia captura.
2. **Cambia el nombre de usuario:** En la sección "Instalación y Uso Local", asegúrate de cambiar `TU-USUARIO` por tu usuario real de GitHub en la URL de clonación.
