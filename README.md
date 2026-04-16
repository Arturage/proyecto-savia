[README.md](https://github.com/user-attachments/files/26770863/README.md)
# Savia Landing

Landing page estática de `Savia`, preparada para publicarse en GitHub Pages sin proceso de build.

## Estructura

- `index.html`: página principal.
- `style.css`: estilos globales.
- `script.js`: interacción del menú, navbar sticky y carrusel de testimonios.
- `404.html`: página de error para GitHub Pages.
- `favicon.svg`: icono del sitio.
- `site.webmanifest`: metadatos básicos de instalación.
- `.nojekyll`: evita transformaciones de Jekyll en GitHub Pages.
- `.github/workflows/deploy-pages.yml`: despliegue automático con GitHub Actions.

## Publicación en GitHub Pages

### Opción recomendada: automática con GitHub Actions

1. Sube este contenido a un repositorio en GitHub.
2. Asegúrate de que la rama principal sea `main`.
3. En GitHub, entra a `Settings` > `Pages`.
4. En `Build and deployment`, selecciona `GitHub Actions`.
5. Haz push a `main`.

El workflow publicará el sitio automáticamente.

### Opción manual

1. Sube los archivos al root del repositorio.
2. Ve a `Settings` > `Pages`.
3. En `Build and deployment`, elige `Deploy from a branch`.
4. Selecciona la rama `main` y la carpeta `/ (root)`.

## Desarrollo local

Como es un sitio estático, puedes abrir `index.html` directamente en el navegador.

Si prefieres servirlo localmente:

```powershell
cd "C:\Users\Julia\OneDrive\info[rage]\.claude\savia-landing"
python -m http.server 8080
```

Luego abre `http://localhost:8080`.

## Personalización rápida

- Cambia textos y secciones en `index.html`.
- Ajusta colores y layout en `style.css`.
- Reemplaza enlaces de botones por URLs reales de Google Play, login o contacto.
- Si usas dominio propio, añade el archivo `CNAME`.

## Notas

- El sitio depende de Google Fonts y del CDN de `lucide` para iconos.
- No requiere Node.js, React ni compilación.
