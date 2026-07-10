# hack_g_a_6_pages

Un sitio web estático simple desplegado automáticamente en GitHub Pages.

## Descripción

Este es un proyecto de página web estática que se deploya automáticamente a GitHub Pages cada vez que se realiza un push a la rama `main`.

## Características

- 📄 Sitio web estático HTML puro
- 🚀 Despliegue automático con GitHub Actions
- 📱 Responsive design listo
- 🔧 Fácil de personalizar

## Estructura del Proyecto

```
.
├── index.html          # Página principal del sitio
├── README.md           # Este archivo
└── .github/
    └── workflows/
        └── deploy.yml  # Configuración de despliegue automático
```

## Despliegue

El sitio se deploya automáticamente a GitHub Pages mediante el workflow `.github/workflows/deploy.yml`:

- **Trigger**: Cada push a la rama `main`
- **Destino**: GitHub Pages
- **URL**: https://mepc199221.github.io/hack_g_a_6_pages/

## Cómo Usar

1. Clona el repositorio
   ```bash
   git clone https://github.com/mepc199221/hack_g_a_6_pages.git
   cd hack_g_a_6_pages
   ```

2. Realiza cambios en `index.html` o agrega nuevos archivos HTML

3. Confirma y sube los cambios
   ```bash
   git add .
   git commit -m "Descripción de cambios"
   git push origin main
   ```

4. El despliegue ocurre automáticamente. Verifica el estado en la pestaña "Actions"

## Desarrollar Localmente

Para probar localmente:

```bash
# Opción 1: Usar un servidor HTTP simple
python -m http.server 8000

# Opción 2: Abrir directamente en el navegador
open index.html
```

Luego abre `http://localhost:8000` en tu navegador.

## Personalización

- Edita `index.html` para cambiar el contenido
- Agrega estilos CSS en etiquetas `<style>` o archivos CSS externos
- Agrega interactividad con JavaScript

## Licencia

Este proyecto está disponible bajo la licencia MIT.