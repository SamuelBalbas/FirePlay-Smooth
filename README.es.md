<p align="center">
  <img src="branding/icon-1024.png" alt="FirePlay" width="112">
</p>

<h1 align="center">FirePlay Smooth</h1>
<p align="center">
  Receptor AirPlay de código abierto para Amazon Fire TV y Fire TV Stick<br>
  <a href="README.md">Read in English</a> ·
  <a href="https://github.com/SamuelBalbas/FirePlay-Smooth/releases/download/0.3.1/FirePlay-0.3.1.apk"><strong>Descargar APK 0.3.1</strong></a> ·
  <a href="https://github.com/SamuelBalbas/FirePlay-Smooth/releases/tag/0.3.1">Notas de la versión y SHA-256</a>
</p>

Mira los vídeos de tu iPhone en el Fire TV. FirePlay Smooth guarda un segundo
de vídeo y audio en un búfer y usa el reloj del audio para marcar el ritmo de
las imágenes. Así, aunque los fotogramas lleguen a intervalos irregulares,
el movimiento se ve más fluido.

**La tele va alrededor de un segundo por detrás del iPhone.** Para ver un vídeo
de Fotos apenas lo notarás, pero el retraso dificulta jugar o interactuar en
directo. No se reproduce contenido protegido con DRM, como el de Netflix o Disney+.

Versión probada en un Fire TV Stick 4K Max de primera generación con Fire OS 7.
En la versión 0.3.1, el sonido puede ir unos 0,2 segundos desfasado durante los
primeros 15 segundos. El ritmo de imagen aún puede variar en algunos momentos.

## Instalar en el Fire TV

1. [Descarga FirePlay-0.3.1.apk](https://github.com/SamuelBalbas/FirePlay-Smooth/releases/download/0.3.1/FirePlay-0.3.1.apk) en el ordenador.
   Si tienes instalado el FirePlay original, desinstálalo antes. Las dos versiones usan el mismo paquete de Android.
2. Conecta el ordenador y el Fire TV a la misma red local. Activa la depuración ADB en el Fire TV y busca su dirección IP en los ajustes de red.
3. Abre una terminal en la carpeta de descarga. Sustituye `192.168.1.50` por la IP de tu Fire TV y acepta la solicitud de conexión en la tele.

```bash
adb connect 192.168.1.50:5555
adb install -r FirePlay-0.3.1.apk
```

Después de instalar la aplicación puedes desactivar la depuración ADB.

## Reproducir tu primer vídeo

1. Conecta el iPhone a la misma red local que el Fire TV.
2. Abre **FirePlay** en la tele. La aplicación instalada conserva ese nombre.
3. En **Fotos** del iPhone, abre un vídeo y pulsa **Compartir → AirPlay**.
4. Elige **FirePlay TV** y espera un momento a que empiece la reproducción.

## Compilar desde el código

Necesitas JDK 17, Gradle 8.7, Android SDK Platform 34, NDK 27.3.13750724 y CMake 3.22.1.
Ejecuta estos comandos en Bash para compilar la rama principal para ARM:

```bash
git clone https://github.com/SamuelBalbas/FirePlay-Smooth.git
git clone --depth 1 https://github.com/KDAB/android_openssl kdab-ssl
cd FirePlay-Smooth
for abi in armeabi-v7a arm64-v8a; do
  mkdir -p third_party/android_openssl/ssl_3/$abi
  cp ../kdab-ssl/ssl_3/$abi/libcrypto.a third_party/android_openssl/ssl_3/$abi/
done
gradle :app:assembleRelease
```

El APK se guarda en `app/build/outputs/apk/release/`. Las compilaciones locales
usan tu clave de depuración, así que quizá tengas que desinstalar el APK publicado
antes de instalar el tuyo.

## Créditos y licencia

FirePlay Smooth es una versión independiente de
[FirePlay de jimnoneill](https://github.com/jimnoneill/FirePlay), basada en
[UxPlay](https://github.com/FDH2/UxPlay). Conserva el historial original de Git.
Se distribuye con licencia [GPL-3.0](LICENSE).
