# Narasi video demo Urusin - LOGICODIX 2026

Naskah siap baca untuk video submission kategori Web, subtema Civic Tech & Community Service.
Target hasil rekaman: **4 menit 50 detik**, dengan batas resmi **3:00 sampai 5:00**.
Pembagian waktu adalah panduan gladi, bukan durasi yang sudah terukur dari rekaman.
Narasi utama dibaca sambil menjalankan aplikasi, termasuk sekitar satu menit penjelasan sambil scroll
landing. Gunakan stopwatch pada gladi untuk memastikan waktu tindakan dan jeda audio tetap muat.

Disusun 13 November 2026 berdasarkan guidebook yang diberikan tim dan source code aplikasi pada commit
`77f1b72c18e6de4468504f59738969e602449e4b`. Commit ini adalah basis analisis, **belum ditetapkan sebagai commit
final submission**. Sebelum merekam, cocokkan kembali naskah dengan commit final yang benar-benar di-deploy.

## Cara memakai naskah

- Bacakan hanya paragraf kutipan pada bagian **Narasi utama**. Petunjuk layar tidak ikut dibacakan.
- Gunakan satu kasus yang berlanjut sampai penutup. Jangan membuka urusan baru di setiap adegan.
- Rekam tindakan dan jawaban aplikasi yang sebenarnya. Jawaban AI tidak ditulis sebelumnya dalam naskah ini.
- Jalur utama menunjukkan chatbot, jawaban bersumber, rencana, penyimpanan dokumen, dan bantuan membaca.
  Pengisian oleh Browser Pendamping tidak diklaim dalam narasi utama karena tidak diperagakan di jalur ini.
- Bila tim ingin mengklaim pengisian portal sebagai fungsi utama video, gunakan ketentuan bagian
  **Bila Browser Pendamping ikut ditampilkan** dan lakukan gladi portal asli terlebih dahulu.

## Narasi utama

### 1. Mengenalkan Urusin sambil scroll landing | 00:00-01:00

**Layar:** halaman awal aplikasi di `https://urusinai.web.id`. Bacakan paragraf berikut mengikuti urutan
scroll. Berhenti sebentar pada tiap judul supaya penonton sempat membaca. Gunakan viewport laptop yang
sama sepanjang rekaman; tidak perlu menjelaskan semua section landing.

**00:00-00:15, hero “Urusan administrasi, kini ada yang menemani”:** perlihatkan logo, nama, dan deskripsi
Urusin. Jangan menganggap ilustrasi percakapan pada hero sebagai jawaban aplikasi yang sedang diproses.

> Kami Tim Urusin, Muhammad Muqorrobin Al Anshori dan Rafi Cahya Mahardika. Urusin membantu keluarga
> memahami dan menyiapkan administrasi kependudukan lewat percakapan, mulai dari mencari persyaratan sampai
> menentukan langkah pengurusan.

**00:15-00:30, scroll ke “Mulai dari cerita, bukan istilah”:** arahkan perhatian pada cara warga
menyampaikan kebutuhan. Deretan nama instansi boleh terlewati, tanpa menyebutnya sebagai mitra resmi.

> Saat anak lahir atau keluarga pindah, warga perlu mencari layanan, memahami persyaratan, dan menentukan
> langkah pertama. Perantau juga perlu memastikan wilayah KTP yang melayani pengurusannya.

**00:30-00:45, scroll ke “Pilih urusanmu, ada yang menemani”:** tunjukkan kartu **Kelahiran** sebagai
pengantar kasus yang akan didemonstrasikan. Tidak perlu membuka kartu dahulu.

> Di Urusin, pengguna mulai dengan bercerita memakai bahasa sehari-hari. Dari cerita itu, sistem membantu
> menentukan kebutuhan, memastikan wilayah layanan, lalu menyusun penjelasan dan langkah berdasarkan
> informasi yang tersedia dari sumber resmi.

**00:45-01:00, lanjut ke “Mulai dalam hitungan menit”:** tunjukkan alur “Ceritakan kebutuhan”, “Siapkan
dokumen”, dan “Temui pendampingmu”. Setelah paragraf ini, masuk ke demonstrasi interaktif. Lewati uraian
kartu fitur yang belum dibuktikan dalam video, termasuk pemeriksaan foto dokumen.

> Pengguna bisa memeriksa rujukannya dan menyiapkan dokumen melalui satu aplikasi. Sekarang kami tunjukkan
> proses yang benar-benar berjalan, memakai contoh pengurusan akta kelahiran untuk keluarga dengan KTP
> Kabupaten Wonogiri.

### 2. Cerita pengguna sebagai input | 01:00-01:25

**Layar:** masuk melalui **Masuk sebagai juri**, lalu tulis pesan berikut di Beranda dan kirim. Sesi ini
memakai aplikasi sebenarnya dengan data contoh; jangan menampilkan atau membuka simulasi portal.

**Pesan yang diketik:**

```text
Anak saya baru lahir di Surabaya. KTP saya Kabupaten Wonogiri. Saya ingin mengurus akta kelahiran. Mulai dari mana?
```

> Saya masuk melalui akun demonstrasi. Contohnya, anak lahir di Surabaya, sementara KTP orang tuanya
> terdaftar di Wonogiri. Saya ketik keadaan keluarga dan kebutuhan akta kelahirannya. Kita lihat bagaimana
> Urusin menanggapi cerita ini.

### 3. Konfirmasi wilayah dan proses | 01:25-01:50

**Layar:** tunggu pertanyaan atau kartu konfirmasi wilayah. Konfirmasikan **Kabupaten Wonogiri** melalui
**Ya, betul** bila kartunya tampil, atau jawab pertanyaan agen melalui chat. Jangan menjawab dua kali.
Biarkan respons asli selesai dan pastikan jawaban bersumber muncul sebelum melanjutkan narasi berikut.

> Urusin memastikan dahulu wilayah KTP pengguna. Ini penting karena tempat anak lahir dan wilayah yang
> melayani pengurusan bisa berbeda. Setelah Wonogiri saya konfirmasi, sistem menggunakan informasi untuk
> wilayah tersebut. Urusin mencari persyaratan dalam basis pengetahuan dari sumber resmi, kemudian
> menyajikannya dalam bahasa yang lebih mudah diikuti pengguna.

### 4. Hasil yang bisa ditindaklanjuti | 01:50-02:15

**Layar:** tunjukkan jawaban dan kartu rencana yang benar-benar muncul. Buka panel **Rencana** dan
**Dokumen**; arahkan kursor ke langkah serta daftar berkas. Belum perlu menekan **Setujui rencana**.

> Hasilnya terlihat di percakapan dan rencana urusan. Saya dapat membaca persyaratan, melihat dokumen yang
> perlu disiapkan, lalu mengikuti urutan langkahnya. Rencana juga memperlihatkan pembagian peran antara
> warga, AI, dan instansi sesuai layanan yang tersedia. Saya dapat menentukan apa yang perlu disiapkan
> lebih dahulu.

### 5. Membuktikan sumber jawaban | 02:15-02:45

**Layar:** klik nomor kutipan pada jawaban, tunjukkan panel **Sumber**, lalu buka satu tautan resmi dari
kutipan tersebut. Perlihatkan domain dan isi sumber; kembali ke tab Urusin dalam rekaman yang sama.
Sorotan kalimat dari Text Fragment bergantung pada dukungan situs dan browser, sehingga tidak wajib muncul.

> Persyaratan pada jawaban ini memiliki rujukan yang bisa saya periksa. Saya buka salah satu kutipannya,
> lalu melihat sumber resminya. Dengan begitu, pengguna dapat menelusuri dasar informasi yang diberikan.
> Jika informasi daerah belum didukung sumber yang cukup, Urusin membedakan panduan umum dan mengarahkan
> warga untuk memastikannya melalui kanal resmi. Keputusan layanan tetap berada pada petugas instansi.

### 6. Membuktikan pengelolaan dokumen | 02:45-03:10

**Layar:** buka **Dokumen** dari navigasi utama. Pilih **Tambah dokumen**, unggah satu gambar atau PDF uji
polos tanpa data pribadi, beri nama **Berkas contoh demo**, dan pastikan berkas muncul dalam daftar.
Jangan memakai scan KTP/KK asli dan jangan menyatakan berkas uji ini sah untuk permohonan pemerintah.

> Pengguna juga dapat menyimpan berkas pendukung di bagian Dokumen. Untuk demonstrasi ini, saya
> mengunggah berkas contoh tanpa data pribadi. Setelah tersimpan, berkas muncul dalam daftar dokumen akun.
> Isi lampiran disimpan melalui jalur brankas terenkripsi dan tidak dikirim sebagai isi pesan kepada
> model AI. Pengguna tetap bisa melihat dan menghapus berkasnya.

### 7. Membuktikan bantuan membaca | 03:10-03:30

**Layar:** kembali ke urusan yang sama melalui sidebar atau Urusanku. Tekan **Bacakan**, diamkan narator
sekitar lima detik agar suara aplikasi terdengar, lalu tekan **Berhenti**. Pastikan suara Bahasa Indonesia
tersedia pada perangkat saat gladi. Gunakan speaker atau rekam audio sistem agar hasilnya terdengar.

> Untuk pengguna yang lebih nyaman mendengarkan, tersedia tombol Bacakan. Kita dengarkan sebentar.

**Jeda narator: biarkan aplikasi membacakan jawaban sekitar lima detik.**

> Pengguna dapat mendengarkan informasi sambil mengikuti langkah di layar, termasuk orang tua yang
> didampingi anggota keluarganya.

### 8. Menunjukkan integrasi AI secara langsung | 03:30-04:15

**Layar:** kirim pertanyaan lanjutan di urusan yang sama. Perlihatkan kondisi memproses dan jawaban nyata
yang muncul. Tunjukkan bahwa konteks wilayah dan urusan sebelumnya tetap dipakai. Arahkan kursor pada
rujukan jawaban bila tersedia. Jangan mengganti jawaban dengan teks buatan saat penyuntingan.

**Pesan yang diketik:**

```text
Dari persyaratan tadi, jelaskan langkah pertama dengan bahasa sederhana dan sertakan sumbernya.
```

> Sekarang saya meminta penjelasan lanjutan dalam urusan yang sama. Pertanyaan ini dikirim ke sistem AI,
> dan kita melihat hasilnya langsung di aplikasi. Urusin menggunakan konteks percakapan dan alat pencarian
> pengetahuan untuk membantu menyusun jawabannya. Di balik percakapan ini, kode mengatur alat yang boleh
> dipakai dan tahap urusannya. Pemisahan tersebut membantu menjaga tindakan sistem tetap sesuai alur,
> sementara pengguna dapat memeriksa jawaban melalui sumber yang ditampilkan.

### 9. Penutup dengan hasil yang terbukti | 04:15-04:50

**Layar:** tetap di urusan yang sama. Tampilkan jawaban terakhir dan panel rencana. Akhiri pada aplikasi
yang berjalan; jangan mengganti layar dengan slide slogan. Jangan menampilkan status pengajuan terkirim.

> Dalam alur ini, keluarga sudah mendapatkan penjelasan persyaratan, sumber yang bisa diperiksa, dan
> rencana untuk menyiapkan pengurusan akta kelahiran. Belum ada permohonan yang dikirim ke pemerintah.
> Itulah manfaat yang kami tunjukkan: membantu warga memahami urusannya dan mengambil langkah berikutnya
> dengan lebih jelas. Urusin, teman mengurus administrasi keluarga, dengan warga tetap memegang kendali.

## Bila Browser Pendamping ikut ditampilkan

Bagian ini adalah pilihan alur, bukan tambahan yang ditumpuk di atas durasi 4:50. Pilih sebelum gladi.
Jika dibutuhkan, ganti adegan 6 dan 7 dengan salah satu pilihan di bawah. Setelah itu tetap tunjukkan
pertanyaan lanjutan AI pada adegan 8 dan sesuaikan penutup dengan hasil sebenarnya.

### Pilihan A: membuka portal asli dari akun juri, tanpa klaim pengisian

Gunakan hanya setelah gladi menunjukkan portal asli bisa dibuka. Pada rencana urusan, tekan
**Setujui rencana**, periksa kartu tujuan, lalu **Setujui dan buka situs**. Biarkan domain portal dan label
**Mode demo: AI hanya melihat** terlihat. Jangan menekan **Lihat contoh pengisian (simulasi)**.

**Narasi pengganti, maksimal 45 detik termasuk waktu tindakan:**

> Dari rencana ini, saya dapat melihat situs resmi yang menjadi tujuan layanan. Saya periksa dahulu
> domain dan keterangan aksesnya, lalu membuka Browser Pendamping. Halaman yang tampil berasal dari
> portal asli. Karena kami menggunakan akun juri dengan data contoh, sesi ini hanya melihat dan
> menavigasi halaman. Sistem tidak mengisi data contoh ke situs pemerintah. Yang kami buktikan di sini
> adalah akses portal melalui aplikasi; keberhasilan pengisian atau pengajuan belum diperagakan.

Jika portal gagal dibuka, jangan membaca kalimat seolah halaman sudah tampil. Kembali ke jalur utama
chatbot atau rekam ulang setelah gangguan pulih. Simulasi tidak dipakai untuk menggantikan bukti ini.

### Pilihan B: pengisian portal asli dengan akun warga

Pilih hanya jika ada pemilik urusan yang bersedia, mempunyai kebutuhan asli, akun portal siap, dan data
pendukung yang benar. Kasus pada adegan 2 harus diganti dengan kebutuhan nyata tersebut. Hindari menaruh
data pribadi di frame sejak persiapan; jangan mengandalkan penyuntingan hasil untuk menyembunyikannya.
Susun ulang waktu berdasarkan gladi nyata, karena login, CAPTCHA, dan pengisian bisa melebihi satu menit.

**Narasi pengganti, dibaca mengikuti tindakan yang benar-benar terlihat:**

> Ini portal resmi tujuan pengurusan. Sebelum mengisi, Urusin menunjukkan data dan berkas yang akan
> digunakan serta meminta izin pengguna. Setelah izin diberikan, kita melihat pengisian yang benar-benar
> terjadi di layar. Login, kode verifikasi, dan CAPTCHA tetap dikerjakan warga. Pengguna memeriksa kembali
> isian dan memegang tombol pengiriman terakhir. Kami hanya menyebut langkah berhasil ketika hasilnya
> sudah terlihat pada portal.

Jika tidak ada pengiriman nyata, tutup dengan: **“Demonstrasi berhenti pada pemeriksaan isian. Belum ada
permohonan yang dikirim.”** Jangan menyebut nomor permohonan, dokumen terbit, atau layanan selesai apabila
hasil itu tidak terlihat. Bila pengiriman nyata dilakukan, penutup perlu menyebut status persis yang tampil;
pengajuan terkirim belum berarti disetujui petugas.

## Dasar ketentuan guidebook

Dokumen yang dibaca: **LOGICODIX-2026-Guidebook (1).pdf**, diberikan tim. Nomor berikut adalah nomor halaman
yang tercetak pada guidebook, bukan urutan halaman pada aplikasi pembaca PDF.

| Ketentuan resmi                                                                                        | Halaman   | Penerapan dalam naskah                                                                           |
| ------------------------------------------------------------------------------------------------------ | --------- | ------------------------------------------------------------------------------------------------ |
| Durasi video 3:00-5:00                                                                                 | 18        | Target produksi 4:50 dengan pembuka landing satu menit; disesuaikan lewat gladi                  |
| Aplikasi benar-benar berjalan dari commit final                                                        | 19        | Rekaman browser pada deployment final; jawaban aplikasi tidak direkayasa                         |
| Identitas aplikasi, alur input-proses-output, pembuktian fungsi, lalu integrasi AI/API secara langsung | 19        | Adegan 1, adegan 2-4, adegan 5-7, lalu adegan 8; penutup di adegan 9                             |
| Rekaman utuh; editing hanya untuk waktu tunggu atau penambahan narasi, teks, dan musik                 | 19        | Satu alur berkesinambungan; perpindahan halaman dilakukan dan direkam secara nyata               |
| Slide, mockup, Figma, animasi, simulasi, dan hasil rekayasa tidak menggantikan demonstrasi             | 19        | Jalur utama menjalankan chatbot nyata; replika portal tidak dipakai sebagai bukti pengisian asli |
| YouTube Public atau Unlisted, dapat diputar tanpa login/izin tambahan                                  | 20        | Uji tautan dari jendela privat sebelum submission                                                |
| Web sudah di-deploy; akun demo serta layanan pendukung tersedia                                        | 20        | Masuk sebagai juri diuji; kuota AI dan layanan dijaga selama penilaian                           |
| Deployment dan video berasal dari commit final yang dicantumkan pada submission                        | 16        | Verifikasi versi sebelum take; hash basis analisis naskah tidak otomatis menjadi hash submission |
| Code freeze dan deadline submission 14 November 2026 pukul 23.59 WIB                                   | 16 dan 21 | Finalisasi kode, deployment, video, dan berkas sebelum batas waktu                               |
| Submission hanya sekali dan tidak bisa diganti/dilengkapi                                              | 21        | Cek repo publik, video, surat orisinalitas, akses aplikasi, dan hash sebelum mengirim            |

Penggunaan akun juri dan berkas contoh di jalur utama menunjukkan fungsi aplikasi yang sesungguhnya.
Ini berbeda dari simulasi portal pemerintah: tidak ada klaim pengisian atau pengajuan pemerintah pada jalur utama.

## Hubungan bukti dengan rubrik

| Rubrik                             | Bobot | Bukti yang ditampilkan atau tersedia untuk pemeriksaan                                                                           |
| ---------------------------------- | ----- | -------------------------------------------------------------------------------------------------------------------------------- |
| Kesesuaian masalah dan solusi      | 25%   | Kasus kelahiran lintas wilayah, pertanyaan pengguna, konfirmasi KTP, dan rencana yang relevan                                    |
| Inovasi dan implementasi teknologi | 25%   | Konteks percakapan, pencarian pengetahuan, kutipan yang bisa dibuka, dan respons AI lanjutan secara langsung                     |
| Rekayasa perangkat lunak           | 25%   | Alur aplikasi bekerja; implementasi pemisahan alat, state urusan, kontrak data, serta pengujian tersedia di repo untuk diperiksa |
| UI/UX                              | 15%   | Bahasa sederhana, rencana dan dokumen dalam konteks urusan, tautan sumber, serta Bacakan yang benar-benar terdengar              |
| Etika dan keamanan digital         | 10%   | Data contoh dijelaskan, tidak ada pengajuan palsu, batas hasil diucapkan, dan jalur dokumen terpisah dari isi pesan model        |

Bobot berasal dari halaman 29 guidebook. Naskah mengarahkan perhatian pada bukti tersebut; naskah tidak
menetapkan nilai juri atau menjanjikan kemenangan.

## Rujukan source code untuk memeriksa klaim

Tautan relatif berikut mengacu pada implementasi di repo. Pemeriksaan kode mendukung penjelasan cara kerja,
sedangkan keberhasilan runtime tetap harus dibuktikan saat gladi dan rekaman.

| Bagian narasi                                | Implementasi yang diperiksa                                                                                                                                                                                                                                                              |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Urutan scroll landing                        | [halaman landing](../../apps/web/src/routes/+page.svelte): hero, pengantar cerita, pilihan urusan, dan cara memulai                                                                                                                                                                      |
| Masuk dahulu dan konfirmasi wilayah          | [Beranda server](../../apps/web/src/routes/beranda/+page.server.ts), [mulai urusan](../../apps/web/src/lib/server/mulai-urusan.ts), [policy gate](../../packages/harness/src/policy.ts)                                                                                                  |
| Persyaratan dengan rujukan                   | [grounding jawaban](../../packages/harness/src/grounding.ts), [pencari RAG](../../packages/rag/src/searcher.ts), [kartu jawaban](../../apps/web/src/lib/components/urusan/KartuJawaban.svelte)                                                                                           |
| Rencana dan pembagian peran                  | [rencana urusan](../../packages/harness/src/rencana.ts), [kartu rencana](../../apps/web/src/lib/components/urusan/KartuRencana.svelte), [panel konteks](../../apps/web/src/lib/components/urusan/PanelKonteks.svelte)                                                                    |
| Dokumen dan isi lampiran                     | [halaman urusan](../../apps/web/src/routes/urusan/[id]/+page.svelte), [komposer](../../apps/web/src/lib/components/urusan/Komposer.svelte), [vault](../../packages/akun/src/vault.ts)                                                                                                    |
| Bacakan dan preferensi tampilan              | [header halaman](../../apps/web/src/lib/components/shell/HeaderHalaman.svelte), [Pengaturan](../../apps/web/src/routes/pengaturan/+page.svelte)                                                                                                                                          |
| Integrasi model dan alat                     | [runtime](../../apps/web/src/lib/server/runtime.ts), [definisi alat](../../packages/harness/src/tools.ts), [policy gate](../../packages/harness/src/policy.ts)                                                                                                                           |
| Batas Browser Pendamping                     | [daerah aktif](../../packages/registry/src/pendamping-aktif.ts), [peran akun dan mode](../../apps/web/src/lib/server/pendamping/pemilik.ts), [izin dan resolver vault](../../apps/web/src/lib/server/vault/resolver.ts), [validator Navigator](../../packages/navigator/src/validasi.ts) |
| Hasil simulasi tidak menjadi pengajuan nyata | [pencatatan hasil sesi](../../apps/web/src/routes/api/urusan/[id]/pendamping/hasil.ts), [regresi demo](../../apps/web/e2e/pendamping-demo.spec.ts)                                                                                                                                       |

## Pemeriksaan sebelum take final

- [ ] Aplikasi yang direkam memakai commit final submission, ditunjukkan oleh versi pada Pengaturan atau `/api/kemampuan`.
- [ ] `/api/ready` menyatakan siap; `/api/kemampuan` menyatakan `llm: "llm"`, AI normal, dan RAG siap. Mode `demo` pada field `llm` berarti provider berskrip dan tidak dipakai untuk membuktikan integrasi model sungguhan. Ini berbeda dari akun demo juri yang bisa memakai model sungguhan.
- [ ] Klaim teknologi mengikuti konfigurasi aktif. Pada pemeriksaan 13 November 2026 sebelum penulisan naskah, versi deployment adalah `77f1b72`, hybrid dan rerank dilaporkan nonaktif. Naskah tidak mengklaim keduanya aktif, dan tidak menyebut nama model/provider yang belum diperiksa.
- [ ] Masuk sebagai juri, satu kasus Wonogiri, jawaban bersumber, kartu rencana, unggah dokumen, dan pertanyaan lanjutan berhasil pada gladi. Catat hasil nyata; jangan menganggap pemeriksaan kode sebagai bukti gladi.
- [ ] Tombol Bacakan tersedia dan suara Bahasa Indonesia terdengar. Bila tidak tersedia, hilangkan adegan serta klaim suara; gunakan waktunya untuk memperlihatkan sumber dan rencana lebih jelas. Tetap jaga durasi minimal tiga menit.
- [ ] Narator berhenti berbicara saat suara aplikasi diputar. Bacakan dengan tenang; waktu tunggu boleh dipotong sesuai ketentuan, tetapi proses dan hasil tidak diganti.
- [ ] Jika memilih Browser Pendamping, jalur portal asli sudah diuji; rencana pengambilan gambar sesuai status akun, dukungan layanan, dan hasil nyata. Pengujian otomatis memakai fixture bukan bukti pengisian di portal pemerintah.
- [ ] Tidak ada NIK, nomor KK, kredensial, isi dokumen pribadi, atau notifikasi pribadi dalam rekaman.
- [ ] Tidak ada angka penghematan waktu, jumlah pengguna, akurasi, cakupan pengisian semua daerah, atau keberhasilan pengajuan yang belum dibuktikan.
- [ ] Lakukan gladi lengkap dengan stopwatch. Sisakan ruang dari batas lima menit; potong penjelasan tambahan sebelum mempercepat seluruh bacaan.
- [ ] Video YouTube Public/Unlisted dapat diputar tanpa login; repo GitHub publik; surat orisinalitas lengkap; layanan AI/API tetap tersedia selama penilaian.

Naskah ini disusun setelah pemeriksaan guidebook dan kode, serta pembacaan endpoint publik kemampuan dan kesiapan.
Perekaman dan gladi lengkap untuk naskah ini belum dilakukan. Dokumen demo lama di folder ini memuat sejumlah
asumsi terdahulu; untuk narasi take ini gunakan dokumen ini dan cocokkan lagi seluruh tombol dengan deployment final.
