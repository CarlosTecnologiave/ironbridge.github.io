# Iron Bridge — Tactical Crowd Runner

Juego arcade 3D **Low-Poly WebGL** sin dependencias externas, pensado para jugar a 60 FPS en navegador de escritorio, móvil (PWA offline) y listo para empaquetarse en Android (`.apk` / `.aab`).

## Características principales
- **Motor 3D WebGL propio (`index.html` / `index (1).html`)**:
  - Océano animado de doble onda (`42×48`) con normales dinámicas, reflejo solar especular, brillo Fresnel y espuma en crestas.
  - Cielo con gradiente atmosférico, sol low-poly con halo, nubes en movimiento, islas montañosas en el horizonte y torres colgantes con cables de suspensión y arco de meta a los `500 m`.
  - **Biomas por Zona**: *Puente Costero*, *Aguas Profundas*, *Zona Industrial*, *Fortaleza de Acero*, *Mar Carmesí* y *Tormenta Eléctrica*.
  - Sombras de contacto, fogonazos al disparar (`muzzleFlash`), retroceso en tanques y **3 arquetipos de Jefe final** (*Titán Blindado*, *Coloso Cibernético*, *Señor de la Guerra*).
- **Tienda de mejoras infinitas (`8` atributos)**:
  - *Escudo Energético*, *Escuadrón Inicial*, *Potencia de Fuego*, *Gatillo Rápido*, *Munición de Tungsteno*, *Escolta Aérea*, *Núcleo Regenerativo* y *Botín Dorado* sin tope máximo, con escalado por rangos (`R1, R2...`) y barra visual de 5 segmentos.
- **Experiencia móvil y ajustes (`#screen-settings`)**:
  - Pantalla splash de arranque (`#splash`), menú de **Ajustes** (Sonido, Vibración háptica, calidad gráfica `Baja`/`Media`/`Alta` y borrado de progreso en dos pasos), HUD responsive de 2 filas en móvil y soporte para el botón físico **Atrás** en Android.

## Archivos del proyecto
- `index.html` / `index (1).html` — Juego completo autocontenido (HTML + CSS + WebGL + Web Audio).
- `manifest.json` y `sw.js` — Configuración PWA e instalación offline.
- `icons/` — Iconos optimizados (`192×192`, `512×512` y maskable `512×512`).
- `android-app/` — Plantilla lista para **Capacitor 6** (`capacitor.config.json`, `package.json`, `www/`, recursos de Play Store en `store-assets/` y guía completa en [BUILD_APK_GUIDE.md](./android-app/BUILD_APK_GUIDE.md)).

## Cómo probar o compilar el `.apk`
1. **En navegador / servidor local**:
   ```powershell
   python -m http.server 8775 --bind 127.0.0.1
   ```
   Luego abre `http://127.0.0.1:8775/index.html` o `http://127.0.0.1:8775/index%20(1).html`.
2. **En Android (`.apk` / `.aab`)**: sigue los pasos de [android-app/BUILD_APK_GUIDE.md](./android-app/BUILD_APK_GUIDE.md).
