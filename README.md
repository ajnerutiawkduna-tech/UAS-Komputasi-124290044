# UAS-Komputasi-124290044

**Nama:** [Anugrah Dwi Santoso]  
**NIM:** 124290044  
**Program Studi:** Sains Atmosfer dan Keplanetan — ITERA  
**Semester:** Ganjil 2026/2027  

## Struktur Repository

- `ThreeBody/`: Simulasi dinamika gravitasi N-benda sistem tiga bintang (Trisolaris) menggunakan pustaka REBOUND (`ias15`).
  - Parameter NIM 044: `m1 = 1.00 Msun`, `m2 = 0.70 Msun`, `m3 = 0.92 Msun`, `r_p0 = 0.94 AU`, perturbasi `1e-6 AU` (durasi 25 tahun).
  - Berisi skrip Python (`.py`/`.ipynb`), grafik diagnostik (`.png`), animasi orbit (`.gif`), dan laporan PDF Soal 1.
- `Fluida/`: Simulasi CFD aliran angin 3D di sekitar kawasan inti Kampus ITERA menggunakan SimFlow (RNG k-epsilon, 500 iterasi).
  - Geometri 3D mandiri: `kampus_itera.step` (41 komponen solid).
  - Skenario 1 (basis NIM 044): `44 m/s`.
  - Skenario 2 (pembanding): `10 m/s`.
  - Berisi berkas proyek SimFlow kedua skenario, tangkapan layar visualisasi ParaView (`.png`), dan laporan PDF Soal 2.
