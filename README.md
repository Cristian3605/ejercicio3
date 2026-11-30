# Examen - AplicaciÃ³n Web y MÃ³vil Android (React + Bootstrap + Firebase + Cordova)

AplicaciÃ³n web responsiva empaquetada y firmada como aplicaciÃ³n nativa Android (`.apk`) mediante Apache Cordova.

## Funcionalidades Implementadas
- **Interfaz Responsiva:** Estilizada con Bootstrap para adaptaciÃ³n en navegadores y dispositivos mÃ³viles.
- **AutenticaciÃ³n:** Registro e inicio de sesiÃ³n de usuarios mediante Firebase Authentication.
- **Almacenamiento en la Nube:** Subida y gestiÃ³n de archivos mediante Firebase Storage.
- **CompilaciÃ³n MÃ³vil:** Empaquetado hÃ­brido con Apache Cordova, Android SDK (API 36) y Gradle 8.10.2, firmado con certificado digital (`mi-llave.keystore`).

## Estructura del Proyecto
- `www/`: Archivos compilados de la aplicaciÃ³n web (`index.html`, recursos estÃ¡ticos y bundles en `assets/`).
- `config.xml`: ConfiguraciÃ³n principal del proyecto Apache COrdova.
- `package.json`: Dependencias y configuraciÃ³n de plugins de Cordova.
- `apk-firmado/`: Contiene el instalador final `app-release.apk` firmado y probado en dispositivo fÃ­sico Android.

## InstalaciÃ³n y EjecuciÃ³n
1. Para probar en Android, descargar e instalar el archivo `app-release.apk` en un dispositivo con Android habilitando la instalaciÃ³n desde orÃ­genes desconocidos.
2. Para recompilar desde el cÃ³digo fuente ejecutando en la terminal: `npm install`, luego `cordova platform add android` y finalmente `cordova build android --release`.
