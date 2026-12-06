# Lanchas HDP

Catálogo y galería de lanchas en polietileno de alta densidad (HDPE).

## Ver en tu computadora

Abre `index.html` con la extensión Live Server de VS Code, o haz doble clic sobre el archivo.

## Publicar

```powershell
git init
git add .
git commit -m "Primera versión del catálogo"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/lanchas-hdp.git
git push -u origin main
```

Luego en app.netlify.com: **Add new site → Import an existing project → GitHub**, elige el repositorio y haz clic en **Deploy**.

## Notas

- Las fotos y lanchas que se suben desde el panel de carga se guardan solo en el navegador donde se cargan. Para que las vean todos los visitantes hace falta una base de datos (Supabase).
- Los precios, datos y especificaciones son de ejemplo.
- El panel de carga todavía no tiene contraseña: no publiques el enlace de forma abierta hasta protegerlo.
