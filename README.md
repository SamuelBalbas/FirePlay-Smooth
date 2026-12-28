<p align="center">
  <img src="branding/icon-1024.png" alt="FirePlay" width="112">
</p>

<h1 align="center">FirePlay Smooth</h1>
<p align="center">
  Open-source AirPlay receiver for Amazon Fire TV and Fire TV Stick<br>
  <a href="README.es.md">Leer en español</a> ·
  <a href="https://github.com/SamuelBalbas/FirePlay-Smooth/releases/download/0.3.1/FirePlay-0.3.1.apk"><strong>Download APK 0.3.1</strong></a> ·
  <a href="https://github.com/SamuelBalbas/FirePlay-Smooth/releases/tag/0.3.1">Release notes &amp; SHA-256</a>
</p>

Watch videos from your iPhone on a Fire TV. FirePlay Smooth buffers one second of
audio and video and uses the audio clock to pace the frames. This helps keep
motion smooth when frames arrive at uneven intervals.

**The TV runs about a second behind your phone.** That's fine for watching a
video from Photos, but makes games and live interaction awkward. DRM-protected
video from services such as Netflix and Disney+ won't play.

Tested on a first-generation Fire TV Stick 4K Max running Fire OS 7.
In 0.3.1, audio may be about 0.2 seconds out of sync during the first 15 seconds.
Frame pacing can still vary occasionally.

## Install on Fire TV

1. [Download FirePlay-0.3.1.apk](https://github.com/SamuelBalbas/FirePlay-Smooth/releases/download/0.3.1/FirePlay-0.3.1.apk) to your computer.
   If you have the original FirePlay installed, uninstall it first. Both editions use the same Android package.
2. Connect your computer and Fire TV to the same local network. Enable ADB debugging on the Fire TV and find its IP address in the network settings.
3. Open a terminal in the download folder. Replace `192.168.1.50` with your Fire TV's IP address and accept the connection prompt on the TV.

```bash
adb connect 192.168.1.50:5555
adb install -r FirePlay-0.3.1.apk
```

You can turn ADB debugging off after installation.

## Play your first video

1. Connect the iPhone to the same local network as your Fire TV.
2. Open **FirePlay** on the TV. The installed app still uses that name.
3. In **Photos** on your iPhone, open a video and tap **Share → AirPlay**.
4. Choose **FirePlay TV** and allow a moment for playback to start.

## Build from source

Use JDK 17, Gradle 8.7, Android SDK Platform 34, NDK 27.3.13750724 and CMake 3.22.1.
Run these commands in Bash to build the main branch for ARM:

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

The APK is written to `app/build/outputs/apk/release/`. Local builds use your
debug signing key, so installing over the published APK may require uninstalling it first.

## Credits and license

FirePlay Smooth is an independently maintained version of
[FirePlay by jimnoneill](https://github.com/jimnoneill/FirePlay), built on
[UxPlay](https://github.com/FDH2/UxPlay). The original Git history is preserved.
Distributed under [GPL-3.0](LICENSE).
