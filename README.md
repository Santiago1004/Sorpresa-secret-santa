# Sorpresa para Cristine

Mini presentación web estática para publicar gratis con GitHub Pages.

## Archivos
- `index.html`: página completa (HTML, CSS y JavaScript; no requiere dependencias).
- `entrega-mii.mp4`: video de entrega que proporcionaste.

## Probar localmente
La forma más sencilla es abrir `index.html` en un navegador. Para una prueba más fiel, desde esta carpeta ejecuta:

```bash
python -m http.server 8000
```

Luego abre `http://localhost:8000`.

## Publicar con GitHub Pages
1. Inicia sesión en GitHub y crea un repositorio nuevo, por ejemplo `sorpresa-cristine`.
2. Sube `index.html`, `entrega-mii.mp4` y (opcionalmente) este `README.md` a la raíz del repositorio.
3. En el repositorio, abre **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/(root)`, y pulsa **Save**.
6. Espera a que GitHub Pages publique el sitio. La URL tendrá un formato parecido a `https://TU-USUARIO.github.io/sorpresa-cristine/`.

## Antes del evento
- Abre el enlace desde el teléfono que usarás y prueba el video con el volumen activado.
- Mantén el teléfono en horizontal para que el video se vea más grande.
- Deja cargada la página antes de entregar el teléfono; el video empieza al pulsar el botón.
- Si quieres compartirlo mediante QR, genera un código QR con la URL publicada.

No hay backend, cuentas, claves ni servicios externos. El repositorio será público si usas GitHub Pages con un repositorio público; evita añadir información privada.
