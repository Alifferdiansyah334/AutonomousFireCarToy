# Autonomous Fire Car Toy (ESP32)

Firmware mobil pemadam kebakaran mainan yang bergerak otomatis, berbasis **ESP32**. Mobil berjalan sendiri sambil menghindari rintangan dengan tiga sensor ultrasonik, mendeteksi api dengan flame sensor, lalu mengaktifkan relay (pompa/kipas pemadam). Selain itu ada sensor gas MQ-7 dan servo yang terus menyapu kiri-kanan.

![ESP32](https://img.shields.io/badge/ESP32-DevKit%20V1-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-C%2B%2B-00979D?logo=arduino&logoColor=white)

## Fitur Utama

- **Deteksi api**: flame sensor bersifat *active LOW*. Saat api terdeteksi, mobil berhenti, relay menyala (`HIGH`) selama 3 detik, lalu sensor dibaca ulang.
- **Navigasi otonom**: tiga sensor ultrasonik HC-SR04 (kanan, tengah, kiri) dengan ambang jarak 30 cm.
  - Semua sisi lebih dari 30 cm → **maju**.
  - Semua sensor ≤ 10 cm → **mundur** sebentar lalu berhenti.
  - Kondisi lain → berhenti, mundur sedikit, lalu **belok** ke sisi yang lebih lega (kanan bila jarak kanan > kiri, selain itu kiri).
- **Deteksi gas CO (MQ-7)**: output digital *active LOW*. Saat gas terdeteksi, LED onboard ESP32 (GPIO 2) berkedip.
- **Servo penyapu**: servo bergerak 0°–180° bolak-balik (langkah 5°, interval 15 ms) dan tidak memblokir loop karena memakai `millis()`.
- **Penggerak 4 roda**: dua motor driver (L298N atau sejenisnya, 4 input per driver) untuk sisi kiri dan kanan.
- **Log Serial** (115200 baud): status sensor api, gas, sudut servo, arah gerak, dan jarak ketiga sensor.

## Tech Stack

- Board: ESP32 DOIT DevKit V1 (`esp32:esp32:esp32doit-devkit-v1`)
- Bahasa: Arduino C++
- Library: [`ESP32Servo`](https://github.com/madhephaestus/ESP32Servo)
- Tooling: Arduino IDE / ekstensi Arduino di VS Code (`.vscode/arduino.json`)

## Skema Pin (`damkars.ino`)

| Komponen | Pin ESP32 | Keterangan |
| :--- | :--- | :--- |
| Flame sensor (DO) | GPIO 39 | Input, LOW = api terdeteksi |
| MQ-7 (DO) | GPIO 21 | Input, LOW = gas terdeteksi |
| Servo (sinyal) | GPIO 17 | `ESP32Servo` |
| Relay (pompa/pemadam) | GPIO 13 | Output, HIGH = aktif |
| LED onboard | GPIO 2 | Indikator gas |
| Motor driver 1 (roda kiri) IN1 / IN2 / IN3 / IN4 | GPIO 23 / 19 / 18 / 5 | IN1–IN2 roda kiri belakang, IN3–IN4 roda kiri depan |
| Motor driver 2 (roda kanan) IN1 / IN2 / IN3 / IN4 | GPIO 22 / 15 / 4 / 16 | IN1–IN2 roda kanan belakang, IN3–IN4 roda kanan depan |
| Ultrasonik 1 (depan kanan) TRIG / ECHO | GPIO 32 / 33 | |
| Ultrasonik 2 (depan tengah) TRIG / ECHO | GPIO 26 / 25 | |
| Ultrasonik 3 (depan kiri) TRIG / ECHO | GPIO 14 / 27 | |

> Catatan: GPIO 39 adalah pin khusus input di ESP32, sehingga cocok untuk sensor. Pin ECHO HC-SR04 mengeluarkan 5V, jadi sebaiknya pakai pembagi tegangan ke ESP32 (3.3V).

## Struktur Proyek

```text
AutonomousFireCarToy/
├── damkars.ino              # Firmware utama mobil pemadam otonom
├── standalone/              # Sketch uji per modul
│   ├── relay/relay.ino      # Uji output on/off 1 detik di GPIO 21
│   ├── servo/servo.ino      # Uji servo (GPIO 17) dipicu flame sensor (GPIO 13)
│   ├── flamesensor/         # (masih kosong)
│   ├── mq7/                 # (masih kosong)
│   └── ultrasonik/          # (masih kosong)
├── .vscode/arduino.json     # Konfigurasi board & port untuk VS Code Arduino
└── build/                   # Hasil kompilasi (.bin, .elf, dll.)
```

## Prasyarat

- Arduino IDE 2.x, atau VS Code dengan ekstensi Arduino
- Board package **esp32 by Espressif Systems**
- Library **ESP32Servo** (lewat Library Manager)
- Kabel USB dan driver USB-serial (CP210x/CH340) sesuai board

## Instalasi & Menjalankan

1. Clone repositori:
   ```bash
   git clone https://github.com/Alifferdiansyah334/AutonomousFireCarToy.git
   ```
2. Buka `damkars.ino` di Arduino IDE.
3. Pilih board **DOIT ESP32 DEVKIT V1** dan port yang sesuai. `.vscode/arduino.json` memakai `COM19` dengan upload speed 921600, jadi ganti port sesuai komputer Anda.
4. Upload, lalu buka Serial Monitor pada **115200 baud** untuk melihat log sensor.

Dengan `arduino-cli`:

```bash
arduino-cli lib install ESP32Servo
arduino-cli compile --fqbn esp32:esp32:esp32doit-devkit-v1 --output-dir build .
arduino-cli upload -p <PORT> --fqbn esp32:esp32:esp32doit-devkit-v1 .
```

## Kalibrasi

Atur parameter ini di `damkars.ino` sesuai kondisi mobil:

- `batasDepan` / `batasSamping`: ambang jarak rintangan (default 30 cm)
- Durasi `delay()` pada `deteksiRintangan()`: lama mundur/belok
- `langkahServo` dan `intervalServo`: kecepatan sapuan servo
- Potensiometer di modul flame sensor dan MQ-7 untuk sensitivitas output digital

## Kontribusi

Silakan buka *issue* atau *pull request* untuk perbaikan dan penambahan fitur.

## Penulis

**Muhammad Alif Ferdyansyah** ([@Alifferdiansyah334](https://github.com/Alifferdiansyah334))
