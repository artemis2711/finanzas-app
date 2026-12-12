# Compilación automática de APK (Capacitor + GitHub Actions)

Este paquete agrega la configuración mínima para compilar tu app **Finanzas Personales** como APK Android directamente en la nube de GitHub, manteniendo la actualización automática desde GitHub Pages (`https://artemis2711.github.io/finanzas-app/`) y los plugins nativos de Capacitor (`App` para el botón Atrás y `LocalNotifications` para notificaciones locales).

## 1. Subir los archivos al repositorio `artemis2711/finanzas-app`

Descomprime este ZIP en la raíz de tu repositorio para que queden exactamente así:

```text
finanzas-app/
├── .github/
│   └── workflows/
│       └── build-apk.yml
├── .gitignore
├── capacitor.config.json
├── package.json
├── index.html          (ya existente)
├── sw.js               (ya existente)
├── manifest.json       (ya existente)
├── icon-192.png        (ya existente)
├── icon-512.png        (ya existente)
└── icon-1024.png       (ya existente)
```

> **Tip desde GitHub Web:** Si subes archivos desde el navegador y no te deja crear carpetas ocultas que empiezan con punto (`.github`), usa el botón **Add file → Create new file** y escribe `.github/workflows/build-apk.yml` en el nombre del archivo: GitHub crea las carpetas automáticamente.

## 2. Generar y descargar el APK

1. Entra a tu repositorio en GitHub y abre la pestaña **Actions**.
2. Selecciona el flujo **Compilar APK Android (Capacitor)** en la columna izquierda.
3. Haz clic en **Run workflow** → **Run workflow** (tarda aprox. 2–3 minutos).
4. Cuando termine en verde, abre esa ejecución y baja hasta la sección **Artifacts**.
5. Descarga `Finanzas-Personales-<versión>.apk`, pásalo a tu teléfono Android e instálalo.

## 3. Cómo funcionan las actualizaciones futuras

- **Cambios en la app (`index.html`, `sw.js`, estilos, lógica):** Solo súbelos a `main` como siempre (actualizando `<meta name="app-build">`). El APK detectará la nueva versión al abrir y se actualizará solo sin reinstalar nada.
- **Cambios nativos (icono de la app, nombre o nuevos plugins Android):** Vuelve a ejecutar **Run workflow** en Actions para descargar un nuevo APK.
