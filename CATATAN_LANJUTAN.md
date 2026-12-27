# Catatan Lanjutan

## Yang berhasil
- Seluruh eksperimen (baseline, model usulan, tiga variasi) berjalan dengan satu seed (42).
- Baseline TF-IDF + LogReg mencapai macro-F1 0,819.

## Yang gagal
- Model usulan (0,674) kalah dari baseline dan dari variasi yang membuang Conv1D atau BiLSTM.
- Model usulan overfit: pada epoch 18 loss latih 0,196, loss validasi 1,106 (terbaik 0,923 pada epoch 13).

## Keterbatasan
- Data kecil dan hanya satu seed, sehingga selisih kecil antarmodel tidak dapat disimpulkan.
- Sebagian label berisik atau tumpang tindih (contoh: lowongan Manual Tester berlabel Software Engineer).
- Penyamaran label belum bersih: "django" masih ada di 96% lowongan Django, "java" di 78% lowongan Java, "backend" di 45% lowongan Backend.
- Teks dipotong pada 400 token; pengaruhnya belum diuji.
- Data berbahasa Inggris dan bukan data Indonesia. Lisensi CC0 adalah keterangan pengunggah; teks berasal dari situs lowongan.

## Tiga ide skripsi
1. Membersihkan dan menganotasi ulang label, atau mengubahnya menjadi klasifikasi multi-label.
2. Membuang boilerplate perusahaan sebelum klasifikasi, lalu membandingkan hasilnya.
3. Memakai encoder pralatih (misalnya DistilBERT) pada pembagian data yang sama.
