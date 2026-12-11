# UAS Keamanan dan Integritas Data – Kelompok 1

Sistem sederhana untuk mengirim dokumen rahasia secara aman menggunakan kriptografi,
beserta pengujian lima skenario serangan.
S1 Sains Data, Universitas Negeri Surabaya – Semester Gasal 2026/2027.

## Anggota
| Nama | NIM |
|---|---|
| [Bagas Yuda Prakoso] | [25031554117] |
| [Hafiz Rafael Irsyad] | [25031554216] |
| [Parama Zaidan Harandi] | [25031554157] |
| [Abdullah Dery Humaydi] | [25031554276] |

## Algoritma
| Primitif | Peran |
|---|---|
| AES-256-GCM | Mengenkripsi isi dokumen (kerahasiaan + integritas) |
| SHA-256 | Sidik jari dokumen |
| Ed25519 | Tanda tangan digital kelompok (autentikasi + nirsangkal) |
| OpenPGP (Kleopatra) | Mengirim laporan akhir ke email dosen |

Paket dokumen memakai urutan **tanda tangan dulu, lalu enkripsi** (sign-then-encrypt).
Format paket: `nonce (12 byte) || AES-GCM(tanda tangan (64 byte) || dokumen)`.

## Isi repositori
| File | Keterangan |
|---|---|
| `UAS_KID_Notebook_ID.ipynb` | Notebook utama: hash, enkripsi, tanda tangan, verifikator, paket dokumen, 5 skenario serangan, dan challenge |
| `kunci_publik_Kelompok_1.pem` | Kunci publik Ed25519 kelompok (untuk verifikasi tanda tangan) |
| `kunci_publik_Kelompok_1.asc` | Kunci publik OpenPGP kelompok (Kleopatra) |
| `.gitignore` | Mencegah kunci privat dan file terenkripsi ikut terunggah |

Kunci privat **tidak** diunggah ke repositori ini.

## Cara menjalankan
1. Buka notebook di Google Colab (File → Upload notebook).
2. Jalankan sel dari atas ke bawah secara berurutan.
3. Saat sel unggah file muncul, unggah file uji (txt, csv, pdf).

## Hasil skenario serangan
| No | Serangan | Hasil |
|---|---|---|
| 1 | Membaca file terenkripsi tanpa kunci | Isi tidak terbaca (byte acak) |
| 2 | Mengubah 1 byte file terenkripsi | Dekripsi gagal (InvalidTag) |
| 3 | Mengubah dokumen bertanda tangan | Verifikasi tanda tangan gagal |
| 4 | Mengirim atas nama kelompok lain | Verifikasi dengan kunci publik asli gagal |
| 5 | Mengubah dokumen lalu menghitung ulang hash | Cek hash lolos, verifikasi tanda tangan gagal |

## Challenge
- **Blockchain versi dokumen:** perubahan versi lama terdeteksi, rantai putus jika blok dihitung ulang
- **Tukar pesan rahasia:** pertukaran file terenkripsi dan bertanda tangan dengan kelompok pasangan via Kleopatra
- **Quantum-ready (ML-DSA-65 vs Ed25519):** tanda tangan ML-DSA 3.309 byte (±52× Ed25519), kunci publik 1.952 byte (61×)

## Fingerprint kunci OpenPGP kelompok
`[927A758639EAB1F2EB45016C097116E62D23BB89]`
