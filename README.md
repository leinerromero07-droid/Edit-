# FIFA 16 Callname Editor — Beta 0.2

Proyecto Android nativo escrito en Kotlin y Jetpack Compose.

## Funciones implementadas en esta beta
- Navegación entre Inicio, Base de datos, Audios y módulos informativos.
- Importación de un archivo de base de datos mediante el selector de documentos de Android.
- Lectura de los primeros bytes del archivo importado para inspección inicial.
- Importación múltiple de archivos de audio desde el teléfono.
- Reproducción de los audios importados y opción para quitarlos de la lista.
- Interfaz inicial del editor de callnames.

## Funciones todavía no implementadas
- Parser del formato binario real de `fifa_ng_db.db` y listado real de jugadores.
- Asignación persistente de callnames por Player ID.
- Lectura, modificación y reconstrucción de BIG/OBB.
- Reemplazo de frases dentro de los recursos de comentarios.
- Exportación de archivos modificados.

## Compilar
Abrir la carpeta en Android Studio con JDK 17 o 21 y sincronizar Gradle.
Se requiere Android SDK Platform 35 y conexión inicial para descargar las dependencias.
Seleccionar Run para instalar en un dispositivo Android conectado o generar un APK desde Build > Build Bundle(s) / APK(s) > Build APK(s).

Esta entrega contiene código fuente. No se ha podido compilar ni probar en un dispositivo desde este entorno porque no hay Android SDK, Gradle ni herramientas de compilación Android disponibles.


## Compilación automática en GitHub Actions
Se incluye `.github/workflows/android.yml`. Después de subir el contenido de este proyecto a un repositorio GitHub:
1. Abre la pestaña Actions.
2. Ejecuta `Build Android APK` (Run workflow), o haz push a `main`.
3. Espera a que el trabajo termine en verde.
4. En Artifacts descarga `FIFA16-Callname-Editor-debug`.
5. Extrae el ZIP y encontrarás `app-debug.apk`.

La APK debug es para pruebas y no está firmada para publicación en Play Store.
