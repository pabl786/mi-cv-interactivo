# Currículum Interactivo de Pablo Torija

Sitio web interactivo y responsivo de currículum profesional, con reproductor de píldoras de vídeo (Google Vids) y asistente conversacional con **Google Gemini** basado en el perfil oficial de Pablo Torija.

🌐 **URL pública:** https://pabl786.github.io/mi-cv-interactivo/

---

## Estructura del Repositorio

```text
mi-cv-interactivo/
├── index.html            # Web completa (HTML5 + CSS3 + JS nativo)
├── perfil_cv.txt         # Base de conocimiento del perfil profesional
├── README.md             # Documentación del proyecto
├── img/
│   └── perfil.jpg        # Foto de perfil extraída de los vídeos
└── videos/               # Píldoras de vídeo en formato MP4
    ├── pitch.mp4         # 1. Elevator Pitch
    ├── proyecto.mp4      # 2. Proyecto Destacado (CircularHub)
    └── habilidades.mp4   # 3. Habilidades Blandas y Motivación en IA
```

> **Importante al subir a GitHub:** sube el **contenido** de esta carpeta directamente a la raíz del repositorio `mi-cv-interactivo` (para que `index.html` y `videos/` estén en el nivel superior, sin carpetas intermedias).

---

## Asistente Virtual con Gemini API

- **Endpoint REST:** `https://generativelanguage.googleapis.com/v1beta/models/{modelo}:generateContent`
- **Modelos disponibles en el selector:** `gemini-3.8-flash` (recomendado), `gemini-3.5-flash-lite` (baja latencia) y `gemini-2.5-flash` (con respaldo automático si hay alta demanda).
- **Seguridad:**
  - Ninguna API Key está escrita en el código fuente.
  - Cada visitante introduce su propia clave de [Google AI Studio](https://aistudio.google.com/app/apikey), que se almacena únicamente en el `localStorage` de su navegador, con botón para probar, ocultar/mostrar y borrar.
- **Prompt Grounding:** El asistente responde únicamente con los datos de `perfil_cv.txt` (inyectados como `system_instruction`) y redirige educadamente al contacto directo cuando falta información.

---

## Despliegue en GitHub Pages

1. Sube `index.html`, `README.md`, `perfil_cv.txt` y la carpeta `videos/` (con los 3 `.mp4`) a la raíz de la rama `main` de tu repositorio `pabl786/mi-cv-interactivo`.
2. En GitHub, ve a **Settings → Pages**.
3. En **Source**, elige `Deploy from a branch`, selecciona `main` y `/ (root)`, y pulsa **Save**.
4. Espera 1–2 minutos y abre `https://pabl786.github.io/mi-cv-interactivo/`.
