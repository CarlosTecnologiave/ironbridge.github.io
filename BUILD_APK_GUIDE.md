# Guía para compilar el `.apk` / `.aab` de Iron Bridge

Tu proyecto ya está preparado para ejecutarse en navegador, instalarse como PWA offline y empaquetarse como app nativa Android con **Capacitor**.

## Contenido listo en esta carpeta
- `www/` — Copia lista para empaquetar (`index.html`, `manifest.json`, `icons/`).
- `capacitor.config.json` — Configuración de Capacitor (`com.ironbridge.runner`, pantalla oscura `#0F1115`, soporte háptico y botón físico Atrás).
- `package.json` — Dependencias de Capacitor (`@capacitor/core`, `@capacitor/android`, `@capacitor/haptics`, `@capacitor/app`, `@capacitor/status-bar`).
- `store-assets/` — Recursos listos para Google Play:
  - `play-icon-512.png` (512×512)
  - `icon-1024.png` (1024×1024)
  - `feature-graphic-1024x500.png` (1024×500)

---

## Opción 1: Compilar el `.apk` en tu PC con Capacitor + Android Studio

Requisitos previos (en esta PC actualmente falta Node.js y Android SDK; Java 8 ya está instalado, aunque Capacitor 6 recomienda **JDK 17**, incluido en Android Studio):
1. Instala **Node.js LTS** (https://nodejs.org/).
2. Instala **Android Studio** (incluye Android SDK y JDK 17).
3. Abre PowerShell en `c:\Users\Carlos Bustillos\Documents\juego ia\android-app` y ejecuta:

```powershell
npm install
npx cap add android
npx cap sync android
```

4. Para generar un `.apk` de prueba directamente:
```powershell
cd android
.\gradlew assembleDebug
```
El archivo quedará en:
`android\app\build\outputs\apk\debug\app-debug.apk`

5. Para publicar en **Google Play Store**, abre el proyecto en Android Studio (`npx cap open android`), ve a **Build → Generate Signed Bundle / APK**, crea tu keystore y genera el `.aab` (`bundleRelease`).

---

## Opción 2: Sin instalar Android Studio (PWA / PWABuilder)
1. Sube la carpeta `c:\Users\Carlos Bustillos\Documents\juego ia` (con `index (1).html`, `manifest.json`, `sw.js` e `icons/`) a un hosting HTTPS gratuito (GitHub Pages, Netlify o Cloudflare Pages).
2. Abre https://www.pwabuilder.com/, pega la URL HTTPS y descarga el paquete **Android (TWA / `.apk` + `.aab`)** listo para instalar o subir a Google Play.
