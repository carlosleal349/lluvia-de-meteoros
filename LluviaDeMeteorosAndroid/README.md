# Lluvia de meteoros para Android

Proyecto Android que empaqueta el juego HTML original dentro de una aplicación WebView.
El juego se ejecuta localmente y no requiere conexión a Internet.

## Crear el APK sin instalar Android Studio

1. Crea un repositorio nuevo en GitHub.
2. Sube el contenido de esta carpeta (incluida la carpeta `.github`).
3. En GitHub abre la pestaña **Actions**.
4. Ejecuta el flujo **Crear APK Android** con **Run workflow** (o espera al primer push).
5. Al terminar, abre la ejecución y descarga el artefacto **Lluvia-de-meteoros-APK**.
6. Descomprime el artefacto: encontrarás `app-debug.apk`.
7. Envía el APK al teléfono e instálalo. Android puede pedir autorización para instalar aplicaciones desde esa fuente.

## Requisitos técnicos

- Android mínimo: 6.0 (API 23).
- Orientación: vertical.
- Pantalla inmersiva y controles táctiles.
- Juego y recursos incluidos en `app/src/main/assets/index.html`.
- Paquete: `com.juegometeoro.lluvia`.

El APK de depuración sirve para instalar y probar. Para distribuirlo públicamente conviene generar una versión release firmada con una clave propia.
