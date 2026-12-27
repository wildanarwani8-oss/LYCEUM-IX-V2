# Mulai di Sini | LYCEUM — Panduan Pembaca

Selamat datang di blueprint **LYCEUM | IX FABER LUDENS**, bagian dari ekosistem di bawah payung **LEGIUM IX CORPORATION**.

Dokumen ini dibuat agar kolaborator baru dapat memahami visi, pengalaman produk, identitas visual, rancangan mesin, dan jalur pengembangan tanpa harus membaca seluruh riwayat percakapan atau audit proyek.

## 1. Apa itu LYCEUM?

LYCEUM | IX FABER LUDENS adalah ekosistem pengetahuan, pendidikan, penelitian, kreativitas, dan penciptaan karya. **RENAISSANCE merupakan identitas pemersatu dan sintesis menyeluruh dari seluruh ekosistem LYCEUM**—menghimpun wahyu, filsafat, ilmu pengetahuan, kreativitas, teknologi, seni, pendidikan, sejarah, dan kebudayaan.

**MVP 30 hari bukan identitas institusi terpisah.** MVP adalah use case/prototipe awal di dalam LYCEUM untuk menguji alur kerja yang bernilai. Content Studio / Kelas Santai Pak Guru Aidan merupakan salah satu modul awal, bukan keseluruhan produk atau representasi penuh RENAISSANCE.

## 2. Cara membaca blueprint

| Jika ingin memahami… | Mulai dari |
|---|---|
| Ringkasan institusi, Founder, LEGIUM IX, 17 Living Agents, dan checkpoint LG-02–LG-04G | [Institutional Governance & Living Agents](14-INSTITUTIONAL-GOVERNANCE-AND-LIVING-AGENTS.md) |
| Visi, tujuan, batas proyek | [Project Charter](00-PROJECT-CHARTER.md) |
| Produk, pengguna, dan pengalaman | [Product & Experience](01-PRODUCT-AND-EXPERIENCE.md) |
| Warna, gaya, komponen, dan arah visual | [Visual Design System](02-VISUAL-DESIGN-SYSTEM.md) |
| Struktur sistem dan batas modul | [Master Architecture](03-MASTER-ARCHITECTURE.md) |
| Cara kerja mesin-mesin utama | [Engine Specifications](04-ENGINE-SPECIFICATIONS.md) |
| Peran AINUN dan tata kelola AI | [AINUN AI Orchestration](05-AINUN-AI-ORCHESTRATION.md) |
| Data, identitas, keamanan | [Data, Identity & Security](06-DATA-IDENTITY-SECURITY.md) |
| Produksi audio, subtitle, dan video | [Media Production Pipeline](07-MEDIA-PRODUCTION-PIPELINE.md) |
| Hubungan dan komunikasi antarmodul | [Integration Blueprint](08-INTEGRATION-BLUEPRINT.md) |
| Target prototipe 30 hari | [MVP 30-Day Plan](09-MVP-30-DAY-PLAN.md) |
| Paket kerja dan syarat penerimaan | [Work Packages](10-WORK-PACKAGES-ACCEPTANCE.md) |
| Bukti, status, dan keputusan terbuka | [Verification & Decisions](11-VERIFICATION-DECISIONS.md) |

## 3. Gambaran mesin

Secara konseptual, alurnya adalah:

1. **Experience Layer** — antarmuka untuk Home/Command Center, Learning, Faber Ludens, Studio, dan AINUN.
2. **Application & Module Layer** — modul pembelajaran, konten, identitas, workflow, dan pengelolaan artefak.
3. **AINUN Orchestration** — menerima tujuan, memecahnya menjadi tugas, memilih kapabilitas yang diizinkan, meminta persetujuan bila diperlukan, lalu melaporkan hasil.
4. **Production Engines** — riset dan naskah, audio/TTS, subtitle, komposisi visual/video, pemeriksaan mutu, dan ekspor.
5. **Data & Trust Layer** — identitas, kepemilikan data, penyimpanan, izin, audit, backup, dan sinkronisasi.

Diagram dan kontrak rinci berada di dokumen arsitektur, spesifikasi engine, orkestrasi, dan integrasi. Gambaran ini adalah rancangan sistem; tidak berarti semua konektor/provider/engine sudah aktif.

## 4. Arah visual

Arah visual blueprint menggunakan **Midnight Blue + Imperial Gold** dengan nuansa Cosmic Renaissance. Area pengalaman utamanya mencakup:

- Home / Imperial Command Center
- Learning / Knowledge & Civilization
- Faber Ludens
- Studio / Content Production
- AINUN / AI Orchestration Center

Dokumen visual menjelaskan arah dan komponen yang diusulkan. Aset final, ukuran, token warna presisi, dan penerapan UI tetap mengikuti aset sumber yang dikonfirmasi serta keputusan pemilik proyek. Jangan mengganti atau membuat ulang lambang resmi berdasarkan interpretasi sendiri.

## 5. Status: rancangan bukan klaim implementasi

Blueprint sengaja membedakan fakta implementasi dari target dan usulan:

- **VERIFIED** — didukung bukti repository atau pengujian yang tersedia.
- **PARTIALLY_VERIFIED** — sebagian saja terbukti.
- **PROPOSED** — rancangan/arah yang diusulkan.
- **NOT_VERIFIED** — belum ada bukti memadai.
- **NOT_RUN** — pengujian atau tindakan belum dijalankan.
- **BLOCKED / HOLD** — menunggu prasyarat atau keputusan.

Contoh penting: target Android-first dan rancangan engine media tidak otomatis membuktikan bahwa seluruh aplikasi Android, provider AI, atau ekspor MP4 sudah berfungsi. Periksa [Verification & Decisions](11-VERIFICATION-DECISIONS.md) sebelum menyimpulkan status fitur.

## 6. Di mana kode berada?

- **Dokumentasi dan keputusan arsitektur:** repository ini, LYCEUM-IX-V2.
- **Implementasi LYCEUM:** repository dan pemilik implementasi belum ditetapkan dalam blueprint ini. Jangan menganggap repository proyek lain sebagai sumber kode LYCEUM.

Jangan menyalin kode aplikasi ke repository dokumentasi. Perubahan implementasi harus dilakukan pada repository engineering yang sesuai dan mengikuti otorisasi proyek.

## 7. Batas identitas dan repository

- LEGIUM IX CORPORATION adalah payung organisasi induk yang ditetapkan Founder untuk seluruh proyek dan entitas LYCEUM.
- LYCEUM | IX FABER LUDENS adalah ekosistem institusional di dalam payung tersebut.
- Semua proyek, program, divisi, unit, dan entitas yang merupakan bagian dari LYCEUM berada di bawah LEGIUM IX CORPORATION.
- RENAISSANCE adalah identitas pemersatu seluruh ekosistem LYCEUM di bawah payung LEGIUM IX.
- Repository engineering `wildanarwani8-oss/RENAISSANCE` tetap terpisah sebagai source of truth teknis; kode, tes, deployment, dan infrastrukturnya tidak otomatis menjadi bukti implementasi LYCEUM.
- Status implementasi LYCEUM hanya boleh didasarkan pada bukti dari implementasi yang secara eksplisit dimiliki dan ditetapkan untuk LYCEUM.

## 8. Prinsip kolaborasi

1. FREE-FIRST dan open-source sejauh layak; hindari ketergantungan wajib pada layanan berbayar.
2. Bangun berdasarkan kontrak modul yang jelas; jangan membuat integrasi tersembunyi.
3. Utamakan keamanan, kepemilikan data, dan perilaku yang dapat dipulihkan.
4. Jangan mengklaim fitur aktif tanpa bukti yang dapat diperiksa.
5. Catat keputusan penting dan perubahan status pada dokumen keputusan.
6. Perubahan berisiko, produksi, dan keputusan ruang lingkup memerlukan persetujuan sesuai tata kelola; AINUN CORE menjalankan fungsi CEO, sedangkan Founder & Supreme Chairman memegang otoritas tertinggi dan persetujuan akhir untuk keputusan strategis serta tindakan berisiko.

**Tujuan panduan ini:** membantu pembaca memahami apa yang sedang dibangun, mengapa arsitekturnya dirancang demikian, bagian mana yang sudah terbukti, dan bagian mana yang masih menjadi pekerjaan.
