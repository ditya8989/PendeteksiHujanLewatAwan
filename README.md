# Pendeteksi Hujan Lewat Foto Awan Sekitar

Android app package `id.aditya.AdityaWeatherLens`.

## Fitur

- Splash screen 3 detik dengan loading indicator.
- CameraX full-screen untuk dokumentasi/foto kondisi cuaca.
- Runtime permission untuk kamera dan lokasi.
- Fused Location Provider untuk mengambil koordinat GPS.
- Retrofit2 ke BMKG sebagai sumber prioritas prakiraan cuaca Indonesia, dengan fallback Open-Meteo dan OpenWeatherMap.
- BMKG default memakai `adm4=31.71.03.1001`; mapping GPS ke kode `adm4` wilayah pengguna dapat ditambahkan sebagai pengembangan berikutnya.
- Floating weather card di atas kamera.
- Capture foto ke galeri dengan weather stamp pada gambar.
- ViewBinding dan pola MVVM ringan.

## Build

Buka folder ini di Android Studio, lalu pilih **Sync Project** dan **Run**.

Untuk build lewat terminal Windows, gunakan JDK bawaan Android Studio:

```powershell
$env:JAVA_HOME='C:\Program Files\Android\Android Studio\jbr'
.\gradlew.bat assembleDebug
```

APK debug akan dibuat di:

```text
app/build/outputs/apk/debug/app-debug.apk
```
