# PWA Geolocalización

Proyecto: PWA que solicita geolocalización y muestra latitud/longitud/precisión.

Instrucciones rápidas para publicar en GitHub Pages (PowerShell):

1) Inicializar git (si aún no lo has hecho):

```powershell
cd 'c:\Users\CC10\Documents\10A\geolocalizacion'
git init
git add .
git commit -m "Initial commit: PWA geolocalizacion"
```

2) (Opcional) Crear el repo en GitHub desde la CLI `gh`:

```powershell
gh repo create <tu-usuario>/<nombre-del-repo> --public --source=. --remote=origin --push
```

Si no usas `gh`, crea el repo en GitHub web y sigue las instrucciones para hacer `git remote add origin` y `git push`.

3) Habilitar GitHub Pages:

- Ve a `Settings` → `Pages` en tu repo.
- Selecciona la rama `main` (o `master`) y la carpeta `/ (root)` y guarda.
- GitHub generará una URL como `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

4) Notas importantes para iOS / PWA:

- GitHub Pages sirve con HTTPS; iOS requiere HTTPS para geolocation.
- En iOS, pide la ubicación desde una interacción del usuario (botón). Ya está implementado.
- Si instalas como app (Add to Home Screen), prueba también desde la app instalada.
- Si no aparece el diálogo de permiso en iOS, revisa `Ajustes → Privacidad → Localización → Safari`.

5) Probar localmente con Live Server:

```powershell
# Instala Live Server extension en VS Code y abre index.html → Open with Live Server
# O para servir con python (para pruebas locales con HTTPS no/si):
# python -m http.server 5500
```

Archivos clave:

- `index.html` — UI y meta tags PWA
- `app.js` — lógica de geolocalización y registro del Service Worker
- `sw.js` — Service Worker mínimo
- `manifest.webmanifest` — manifiesto PWA

Si quieres, puedo:
- crear los íconos (192/512) automáticamente placeholders,
- añadir una rama `gh-pages` y empujar por ti (necesitarás `gh` y permisos),
- o guiar paso a paso la publicación desde tu cuenta.

---
