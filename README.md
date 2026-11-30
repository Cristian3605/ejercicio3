# Ejercicio 3 - Aplicación Web y Móvil Android (React + Bootstrap + Firebase + Cordova)

Aplicación web responsiva empaquetada y firmada como aplicación nativa Android (`.apk`) mediante Apache Cordova.

## Funcionalidades Implementadas
- **Interfaz Responsiva:** Estilizada con Bootstrap para adaptación en navegadores y dispositivos móviles.
- **Autenticación:** Registro e inicio de sesión de usuarios mediante Firebase Authentication.
- **Almacenamiento en la Nube:** Subida y gestión de archivos mediante Firebase Storage.
- **Compilación Móvil:** Empaquetado híbrido con Apache Cordova, Android SDK (API 36) y Gradle 8.10.2, firmado con certificado digital (`mi-llave.keystore`).

## Estructura del Proyecto
- `www/`: Archivos compilados de la aplicación web (`index.html`, recursos estáticos y bundles en `assets/`).
- `config.xml`: Configuración principal del proyecto Apache COrdova.
- `package.json`: Dependencias y configuración de plugins de Cordova.
- `apk-firmado/`: Contiene el instalador final `app-release.apk` firmado y probado en dispositivo físico Android.

## Instalación y Ejecución
1. Para probar en Android, descargar e instalar el archivo `app-release.apk` en un dispositivo con Android habilitando la instalación desde orígenes desconocidos.
2. Para recompilar desde el código fuente ejecutando en la terminal: `npm install`, luego `cordova platform add android` y finalmente `cordova build android --release`.