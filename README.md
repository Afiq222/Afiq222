<p align="center">
  <img src="banner.svg" alt="Seri astronot: skill Claude Code buat pejuang skripsi, TA, dan tesis" width="100%">
</p>

<p align="center">
  <a href="https://docs.claude.com/en/docs/claude-code"><img src="https://img.shields.io/badge/Claude_Code-skills-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code skills"></a>
  <img src="https://img.shields.io/badge/Bahasa-Indonesia-E11D48?style=for-the-badge" alt="Bahasa Indonesia">
  <img src="https://img.shields.io/badge/skill-5-7B5CFF?style=for-the-badge&logo=rocket&logoColor=white" alt="5 skill">
  <img src="https://img.shields.io/badge/lisensi-MIT-22C55E?style=for-the-badge" alt="Lisensi MIT">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/PyMuPDF-PDF-F59E0B?style=flat-square" alt="PyMuPDF">
  <img src="https://img.shields.io/badge/openpyxl-Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="openpyxl">
  <img src="https://komarev.com/ghpvc/?username=Afiq222&style=flat-square&color=7B5CFF&label=pengunjung" alt="pengunjung">
</p>

# Halo 👋🚀

Selamat datang di **seri astronot**: kumpulan skill [Claude Code](https://docs.claude.com/en/docs/claude-code) buat mahasiswa tingkat akhir yang lagi berjuang sama skripsi, TA, atau tesis. Semuanya lahir dari pengalaman nyata ngerjain proposal TA yang direvisi puluhan kali, terus dirapikan biar bisa dipakai siapa aja.

Prinsip seri ini sama semua: **naskah tetap punyamu.** Claude bantu nyusun, meriksa, dan ngejelasin, tapi keputusan tetap di tanganmu. Nggak ada yang dihapus tanpa izin, nggak ada rujukan yang dikarang, dan setiap klaim harus bisa ditunjuk halaman sumbernya.

## 🛰️ Skill di seri astronot

| Skill | Buat apa | Kapan dipakai |
|---|---|---|
| ✍️ [**astronot-nulis**](https://github.com/Afiq222/astronot-nulis) <br><img src="https://img.shields.io/github/stars/Afiq222/astronot-nulis?style=social" alt="stars"> | Nulis dan revisi naskah per versi, ditelaah "pemeriksa kutipan" dan "pembimbing kritis", lengkap dengan aturan gaya akademik dan pemadatan halaman | Sepanjang masa revisi |
| 🔍 [**astronot-cekkutipan**](https://github.com/Afiq222/astronot-cekkutipan) <br><img src="https://img.shields.io/github/stars/Afiq222/astronot-cekkutipan?style=social" alt="stars"> | Cek tiap kalimat bersitasi terhadap PDF sumbernya, stabilo buktinya di salinan PDF, laporan per klaim | Sebelum kirim ke dosen, sebelum sidang |
| 🔭 [**astronot-nyaripaper**](https://github.com/Afiq222/astronot-nyaripaper) <br><img src="https://img.shields.io/github/stars/Afiq222/astronot-nyaripaper?style=social" alt="stars"> | Susun *search string*, log pencarian di Excel, kriteria seleksi, alur penyaringan ala PRISMA | Waktu nyusun Bab 2 / tinjauan pustaka |
| 🎤 [**astronot-latiansidang**](https://github.com/Afiq222/astronot-latiansidang) <br><img src="https://img.shields.io/github/stars/Afiq222/astronot-latiansidang?style=social" alt="stars"> | Claude jadi dosen penguji: bank soal dari naskahmu, simulasi tanya-jawab, rekap kelemahan | Menjelang seminar proposal / sidang |
| 🧹 [**astronot-beresinfolder**](https://github.com/Afiq222/astronot-beresinfolder) <br><img src="https://img.shields.io/github/stars/Afiq222/astronot-beresinfolder?style=social" alt="stars"> | Beresin folder TA tanpa ngehapus apa pun: inventaris, cari duplikat, salin ke struktur rapi dengan log | Kapan aja foldermu mulai kacau |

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

## 🌍 Bukan cuma Claude Code

| Skill | claude.ai / Claude Desktop | ChatGPT / Gemini (ditempel manual) |
|---|---|---|
| latiansidang | ✅ penuh | ✅ penuh |
| cekkutipan | ✅ unggah naskah + PDF | ⚠️ tanpa stabilo otomatis |
| nyaripaper | ✅ termasuk log Excel | ⚠️ Excel tergantung fitur Python |
| nulis | ⚠️ tanpa subagen | ⚠️ sebagai panduan gaya dan telaah |
| beresinfolder | ❌ butuh folder lokal | ❌ butuh folder lokal |

Cara pasangnya ada di bagian **"Pakai di luar Claude Code"** di README tiap skill.

## 🪐 Catatan

Semua skill berlisensi MIT: bebas dipakai, diubah, dan dibagikan. Kalau nemu bug atau punya ide, buka *issue* di repo masing-masing ya.
