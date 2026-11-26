# Currículum Interactivo de Pablo Torija 🚀

Sitio web interactivo y moderno de currículum profesional, con asistente conversacional inteligente potenciado por **Google Gemini** y reproductor de píldoras de vídeo en 30 segundos.

---

## 📁 Estructura del Proyecto

```
cv-pablo-torija/
├── index.html            # Archivo único 100% responsivo (HTML5 + CSS3 + JS nativo)
├── README.md             # Instrucciones de uso y despliegue
└── videos/               # Carpeta para las 3 píldoras de vídeo (30s cada una)
    ├── pitch.mp4         # 1. Elevator Pitch (30s)
    ├── proyecto.mp4      # 2. Proyecto Destacado (CircularHub) (30s)
    └── habilidades.mp4   # 3. Habilidades Blandas y Motivación en IA (30s)
```

---

## 🎬 Colocación de los Vídeos

Simplemente copia tus tres archivos de vídeo en formato MP4 dentro de la carpeta `videos/` con los nombres exactos:
1. `pitch.mp4`: Tu elevator pitch sintetizado en 30s.
2. `proyecto.mp4`: Explicación de CircularHub y tus aportaciones en 30s.
3. `habilidades.mp4`: Tu enfoque de trabajo, adaptabilidad y uso de la IA en 30s.

> Si abres la página antes de colocar los vídeos, la interfaz mostrará un indicador informativo elegante sin romper el diseño.

---

## 🤖 Asistente Virtual Inteligente (Gemini API)

- **Endpoint oficial**: REST v1beta de Google AI Studio.
- **Modelos compatibles**: `gemini-2.5-flash` (por defecto) y `gemini-1.5-flash`.
- **Seguridad y Privacidad**:
  - **Sin claves en el código**: El código está 100% libre de credenciales.
  - El visitante puede introducir su propia clave de [Google AI Studio](https://aistudio.google.com/app/apikey) (gratuita).
  - La clave se almacena exclusivamente en su propio navegador (`localStorage`), con opción de ver/ocultar y borrar en cualquier momento.
- **Reglas del Asistente**: Respeta de forma estricta las directrices y la base de conocimiento oficial de Pablo Torija.

---

## 🌐 Cómo Desplegar en GitHub Pages (en 2 minutos)

1. **Crear repositorio en GitHub**:
   - Crea un nuevo repositorio público (por ejemplo, `cv-pablo-torija`).
2. **Subir los archivos**:
   - Sube `index.html` y la carpeta `videos/` con tus clips a la rama `main`.
3. **Activar GitHub Pages**:
   - Entra en tu repositorio en GitHub > **Settings** > **Pages**.
   - En **Build and deployment** > **Source**, selecciona `Deploy from a branch`.
   - Selecciona la rama `main` y la carpeta `/ (root)`.
   - Haz clic en **Save**.
4. ¡Listo! Tu currículum interactivo estará en línea en:
   `https://<tu-usuario>.github.io/cv-pablo-torija/`
