# Proyecto Android (.apk) — Clasificación Mundial

Este paquete incluye:
- `www/index.html`: Aplicación completa de **Selecciones Nacionales**, **Clubs Mundiales (incluyendo Segunda División de España)**, **Partidos Amistosos**, clasificación global y por confederaciones, historial de enfrentamientos, autoguardado y respaldo/importación en `.json`.
- `.github/workflows/build-apk.yml`: Compilación automática en la nube para generar `app-debug.apk` sin necesidad de instalar Android Studio en tu equipo.

## Cómo obtener el archivo `.apk` en 3 pasos (sin Android Studio)
1. Sube esta carpeta a un repositorio de **GitHub** (público o privado).
2. Ve a la pestaña **Actions** del repositorio y pulsa **Run workflow** en **Compilar APK Android**.
3. Al terminar (unos 2-3 minutos), entra en la ejecución y descarga el artefacto `clasificacion-mundial-debug-apk` (`app-debug.apk`), pásalo a tu móvil Android e instálalo.

## Compilación local (si tienes Node.js + Android Studio / SDK)
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
El `.apk` quedará en `android/app/build/outputs/apk/debug/app-debug.apk`.
