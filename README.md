# Halo 👋🚀

Selamat datang di **seri astronot**: kumpulan skill [Claude Code](https://docs.claude.com/en/docs/claude-code) buat mahasiswa tingkat akhir yang lagi berjuang sama skripsi, TA, atau tesis. Semuanya lahir dari pengalaman nyata ngerjain proposal TA yang direvisi puluhan kali, terus dirapikan biar bisa dipakai siapa aja.

Prinsip seri ini sama semua: **naskah tetap punyamu.** Claude bantu nyusun, meriksa, dan ngejelasin, tapi keputusan tetap di tanganmu. Nggak ada yang dihapus tanpa izin, nggak ada rujukan yang dikarang, dan setiap klaim harus bisa ditunjuk halaman sumbernya.

## 🛰️ Skill di seri astronot

| Skill | Buat apa | Kapan dipakai |
|---|---|---|
| ✍️ [**astronot-nulis**](https://github.com/Afiq222/astronot-nulis) | Nulis dan revisi naskah per versi, ditelaah "pemeriksa kutipan" dan "pembimbing kritis", lengkap dengan aturan gaya akademik dan pemadatan halaman | Sepanjang masa revisi |
| 🔍 [**astronot-cekkutipan**](https://github.com/Afiq222/astronot-cekkutipan) | Cek tiap kalimat bersitasi terhadap PDF sumbernya, stabilo buktinya di salinan PDF, laporan per klaim | Sebelum kirim ke dosen, sebelum sidang |
| 🔭 [**astronot-nyaripaper**](https://github.com/Afiq222/astronot-nyaripaper) | Susun *search string*, log pencarian di Excel, kriteria seleksi, alur penyaringan ala PRISMA | Waktu nyusun Bab 2 / tinjauan pustaka |
| 🎤 [**astronot-latiansidang**](https://github.com/Afiq222/astronot-latiansidang) | Claude jadi dosen penguji: bank soal dari naskahmu, simulasi tanya-jawab, rekap kelemahan | Menjelang seminar proposal / sidang |
| 🧹 [**astronot-beresinfolder**](https://github.com/Afiq222/astronot-beresinfolder) | Beresin folder TA tanpa ngehapus apa pun: inventaris, cari duplikat, salin ke struktur rapi dengan log | Kapan aja foldermu mulai kacau |

## 🧭 Urutan pakai yang enak

```
beresinfolder ──▶ nyaripaper ──▶ nulis ⇄ cekkutipan ──▶ latiansidang
  (rapikan)       (Bab 2)        (revisi berulang)        (siap sidang)
```

## ⚡ Pasang cepat

Butuh [Claude Code](https://docs.claude.com/en/docs/claude-code) dan Git. Pasang semuanya sekaligus (PowerShell atau Bash):

```
git clone https://github.com/Afiq222/astronot-nulis         "$HOME/.claude/skills/astronot-nulis"
git clone https://github.com/Afiq222/astronot-cekkutipan    "$HOME/.claude/skills/astronot-cekkutipan"
git clone https://github.com/Afiq222/astronot-nyaripaper    "$HOME/.claude/skills/astronot-nyaripaper"
git clone https://github.com/Afiq222/astronot-latiansidang  "$HOME/.claude/skills/astronot-latiansidang"
git clone https://github.com/Afiq222/astronot-beresinfolder "$HOME/.claude/skills/astronot-beresinfolder"
pip install pymupdf openpyxl
```

Lalu buka Claude Code di folder TA-mu dan ketik `/astronot-nulis` (atau skill lain), atau langsung ngobrol kayak biasa: "cek kutipan Bab 2-ku", "latian sidang yuk".

## 🪐 Catatan

Semua skill berlisensi MIT: bebas dipakai, diubah, dan dibagikan. Kalau nemu bug atau punya ide, buka *issue* di repo masing-masing ya.
