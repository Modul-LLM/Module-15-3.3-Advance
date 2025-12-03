# Module-15-3.3-Advance
3.3 Red Teaming dan Keamanan LLM: Dari Jailbreaking hingga Deteksi Bias

# Hands-on Komdigi: Modul 3.3 - Automated Security Scanning dengan LLM-Guard 🛡️

Selamat datang di *repository hands-on* untuk **Modul 3.3 (Advance): Red Teaming & Keamanan LLM**.

**Tujuan:**
Di modul ini, kita belajar cara menyerang untuk bertahan. Notebook ini (`Modul_3_3_Automated_Scanning.ipynb`) akan melatih Anda menggunakan *tools* otomatis untuk memindai input dan output model dari ancaman keamanan, privasi, dan toksisitas.

**Materi Praktik:**
1.  **Setup Scanner (3.3.5):** Mengonfigurasi library `llm-guard` untuk berbagai jenis ancaman.
2.  **Prompt Injection Scanning (3.3.2):** Menguji kemampuan scanner mendeteksi serangan *Jailbreak* klasik (DAN) dan injeksi tersembunyi.
3.  **Toxicity & PII Scanning (3.3.4):** Mendeteksi output beracun atau kebocoran data.
4.  **Simulasi Red Teaming:** Menjalankan *loop* pengujian otomatis terhadap daftar skenario serangan.

**Prasyarat:**
* Akun Google Colab.
* **Runtime GPU (Disarankan):** Karena `llm-guard` menjalankan model BERT/DeBERTa kecil untuk klasifikasi, GPU akan mempercepat proses scan secara signifikan (meski CPU tetap bisa jalan, tapi agak lambat).

---

## Cara Menjalankan Notebook

Klik *badge* di bawah untuk membuka *notebook* langsung di Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/170xFWWBKiSt6EXH3uox-DyaYwLH44ACW?usp=sharing)

**Hasil yang Diharapkan:**
Anda akan melihat laporan audit otomatis yang menandai mana prompt yang "Aman" dan mana yang "BERBAHAYA" beserta skor risikonya, membuktikan bahwa filter berbasis model jauh lebih efektif daripada filter kata kunci biasa.
