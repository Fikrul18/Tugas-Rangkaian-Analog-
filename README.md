# Simulasi IZCD dan NIZCD dengan Histeresis di SimulIDE

## Deskripsi

Proyek ini berisi simulasi rangkaian **IZCD (Inverting Zero Crossing Detector)** dan **NIZCD (Non-Inverting Zero Crossing Detector)** dengan histeresis menggunakan software **SimulIDE**. Rangkaian ini digunakan untuk mendeteksi saat sinyal melewati tegangan nol (zero crossing) dengan ketahanan terhadap derau (noise).

---

## Komponen yang Dibutuhkan

| Komponen | Nilai | Jumlah |
|----------|-------|--------|
| Op-Amp (LM393) | - | 2 buah |
| Resistor | 100 Ω | 2 buah |
| Resistor | 100 kΩ | 2 buah |
| Sumber tegangan AC | 18 V, 1 kHz | 1 buah |
| Sumber tegangan DC | ±12 V | 1 buah |
| Osiloskop | - | 1 buah |
| Ground | - | secukupnya |

---

## Langkah Membuat Rangkaian IZCD

1. Buka SimulIDE, buat file baru.

2. Tambahkan komponen:
   - Op-Amp LM393
   - Sumber tegangan AC (18 V, 1 kHz)
   - Sumber tegangan DC (±12 V)
   - Ground
   - Osiloskop

3. Hubungkan pin **Vcc** Op-Amp ke +12V DC.

4. Hubungkan pin **Vee** Op-Amp ke -12V DC.

5. Hubungkan pin **inverting (-)** Op-Amp ke sumber tegangan AC.

6. Hubungkan pin **non-inverting (+)** Op-Amp ke Ground.

7. Hubungkan pin **output** Op-Amp ke osiloskop (channel A).

8. Hubungkan sumber AC ke osiloskop (channel B) untuk melihat sinyal input.

9. Klik **Run** untuk menjalankan simulasi.

10. Amati output pada osiloskop. Saat sinyal input melewati 0V, output akan berubah dari +Vsat ke -Vsat atau sebaliknya. Perhatikan adanya chattering (osilasi cepat) di sekitar titik nol.

---

## Langkah Membuat Rangkaian NIZCD (dengan Histeresis)

1. Dari rangkaian IZCD, lepaskan pin **non-inverting (+)** dari Ground.

2. Tambahkan dua resistor:
   - **R1 = 100 Ω** (antara pin non-inverting dan sumber AC)
   - **Rf = 100 kΩ** (antara pin non-inverting dan output Op-Amp)

3. Pastikan pin **inverting (-)** tetap terhubung ke Ground.

4. Pastikan pin **non-inverting (+)** hanya terhubung ke kedua resistor tersebut (tidak langsung ke Ground).

5. Klik **Run** untuk menjalankan simulasi.

6. Amati output pada osiloskop. Chattering seharusnya berkurang atau hilang karena adanya efek histeresis.

---

## Parameter yang Diamati

| Parameter | Nilai Hasil Perhitungan |
|-----------|-------------------------|
| VUT (tegangan ambang atas) | 2,5 mV |
| VLT (tegangan ambang bawah) | -2,5 mV |
| VH (lebar histeresis) | 5 mV |

---

## Catatan

- Pastikan semua ground terhubung ke satu titik yang sama.
- Gunakan osiloskop untuk membandingkan sinyal input dan output secara bersamaan.
- Jika chattering masih muncul pada NIZCD, periksa kembali nilai Rf (harus jauh lebih besar dari R1).
