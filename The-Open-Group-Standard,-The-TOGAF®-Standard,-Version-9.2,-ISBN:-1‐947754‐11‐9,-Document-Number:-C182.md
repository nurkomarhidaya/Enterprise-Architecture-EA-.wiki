# BAB 1 Introduction

Mengutip dari **The Open Group Standard, The TOGAF® Standard, Version 9.2, ISBN: 1-947754-11-9, Document Number: C182**

Standar TOGAF adalah kerangka kerja untuk Arsitektur Perusahaan. Ini dapat digunakan secara bebas oleh organisasi mana pun yang ingin mengembangkan Arsitektur Perusahaan untuk digunakan dalam organisasi itu (lihat Bagian 1.4.1).

TOGAF®standar adalah kerangka kerja konsensus industri terbuka untuk Arsitektur Perusahaan. Ini adalah kerangka kerja dasar, yang berarti dapat diterapkan pada pengembangan segala jenis arsitektur dalam konteks apa pun. Kerangka dasar ini dilengkapi dengan _The Open Group TOGAF Library_, portofolio materi panduan yang luas dan berkembang, memberikan panduan praktis dalam penerapan kerangka TOGAF dalam konteks tertentu.

Standar TOGAF dikembangkan dan dikelola oleh anggota The Open Group, yang bekerja dalam Forum Arsitektur (www.opengroup.org/arsitektur). Pengembangan asli TOGAF Versi 1 pada tahun 1995 didasarkan pada Kerangka Kerja Arsitektur Teknis untuk Manajemen Informasi (TAFIM), yang dikembangkan oleh Departemen Pertahanan AS (DoD). DoD memberikan izin dan dorongan eksplisit kepada The Open Group untuk menciptakan Versi 1 dari standar TOGAF dengan mengembangkan TAFIM, yang merupakan hasil dari upaya pengembangan selama bertahun-tahun dan investasi Pemerintah AS yang bernilai jutaan dolar.



# 1.1 Struktur Dokumen TOGAF
Struktur dokumen ini mencerminkan struktur dan isi Kemampuan Arsitektur dalam suatu perusahaan, 

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/814e2380-4bc0-4d87-bcbc-135e110f12bc)

Gambar 1-1 Struktur Standar TOGAF

## Ada enam bagian dari dokumen ini:
* **BAGIAN I** (Pengantar (_Introduction_)) Bagian ini memberikan pengantar tingkat tinggi untuk konsep kunci Arsitektur Perusahaan dan khususnya pendekatan TOGAF. Ini berisi definisi istilah yang digunakan di seluruh standar ini.
* **BAGIAN II** (Metode Pengembangan Arsitektur (_Architecture Development Method_))) Bagian ini merupakan inti dari framework TOGAF. Ini menjelaskan Metode Pengembangan Arsitektur TOGAF (ADM) — pendekatan langkah demi langkah untuk mengembangkan Arsitektur Perusahaan.
* **BAGIAN III** (Panduan & Teknik ADM (_ADM Guidelines & Techniques_))) Bagian ini berisi kumpulan pedoman dan teknik yang tersedia untuk digunakan dalam menerapkan pendekatan TOGAF dan TOGAF ADM. Panduan dan teknik tambahan tersedia di Perpustakaan TOGAF.
* **BAGIAN IV** (Kerangka Konten Arsitektur(_Architecture Content Framework_))) Bagian ini menjelaskan kerangka konten TOGAF, termasuk metamodel terstruktur untuk artefak arsitektural, penggunaan Architecture Building Blocks (ABBs) yang dapat digunakan kembali, dan ikhtisar tentang penyampaian arsitektur tipikal.
* **BAGIAN V** (Enterprise Continuum & Tools _(Enterprise Continuum & Tools_))) Bagian ini membahas taksonomi yang tepat dan alat untuk mengkategorikan dan menyimpan output dari aktivitas arsitektur dalam suatu perusahaan.
* **BAGIAN VI** (Kerangka Kemampuan Arsitektur (_Architecture Capability Framework_)) Bagian ini membahas organisasi, proses, keterampilan, peran, dan tanggung jawab yang diperlukan untuk membangun dan mengoperasikan fungsi arsitektur dalam suatu perusahaan.
***

# 1.2 Struktur Perpustakaan TOGAF

Standar ini dilengkapi dengan portofolio bahan panduan, yang dikenal sebagai Perpustakaan TOGAF, untuk mendukung aplikasi praktis dari pendekatan TOGAF. Perpustakaan TOGAF adalah perpustakaan referensi yang berisi pedoman, template, pola, dan bentuk bahan referensi lainnya untuk mempercepat pembuatan arsitektur baru untuk perusahaan.
Perpustakaan TOGAF dikelola di bawah tata kelola The Open Group Architecture Forum.

Sumber daya perpustakaan disusun menjadi empat bagian:
* Bagian 1. Dokumen Yayasan
* Bagian 2. Pedoman dan Teknik Umum
* Bagian 3. Pedoman dan Teknik Khusus Industri
* Bagian 4. Pedoman dan Teknik Khusus Organisasi

Di mana sumber daya di dalam Perpustakaan berlaku untuk penerapan TOGAF ADM dan membuat referensi eksplisit ke "titik jangkar" dalam standar TOGAF, mereka diklasifikasikan di dalam Perpustakaan sebagai dokumen yang Bergantungan. Sumber daya yang memberikan panduan tentang cara menggunakan fitur yang dijelaskan dalam standar diklasifikasikan sebagai Dokumen Pendukung. Sumber daya yang terkait dengan Arsitektur Perusahaan secara umum, dan yang tidak membuat referensi khusus ke standar TOGAF, diklasifikasikan sebagai dokumen Umum EA.

***


# 1.3  Tinjauan Eksekutif
Bagian ini memberikan tinjauan eksekutif tentang Arsitektur Perusahaan, konsep dasar tentang apa itu (bukan hanya nama lain untuk Arsitektur TI), dan mengapa diperlukan. Ini memberikan ringkasan manfaat membangun Arsitektur Perusahaan dan mengadopsi pendekatan TOGAF untuk mencapainya

##  Apa itu perusahaan?
Standar TOGAF menganggap "perusahaan" sebagai kumpulan organisasi yang memiliki tujuan bersama.
Misalnya, suatu perusahaan dapat berupa:
* ■Seluruh perusahaan atau divisi dari perusahaan
* ■Instansi pemerintah atau satu departemen pemerintah
* ■Rantai organisasi yang jauh secara geografis dihubungkan bersama oleh kepemilikan bersama
* ■Sekelompok negara atau pemerintah bekerja sama untuk menciptakan pengiriman atau infrastruktur yang umum atau dapat dibagikan
* ■Kemitraan dan aliansi bisnis yang bekerja sama, seperti konsorsium atau rantai pasokan

Istilah "Perusahaan" dalam konteks "Arsitektur Perusahaan" dapat diterapkan baik untuk seluruh perusahaan, yang mencakup semua aktivitas dan kemampuan bisnisnya, informasi, dan teknologi yang membentuk seluruh infrastruktur dan tata kelola perusahaan, atau untuk satu atau area kepentingan yang lebih spesifik dalam perusahaan. Dalam kedua kasus, arsitektur melintasi banyak sistem, dan beberapa grup fungsional di dalam perusahaan.
Kebingungan sering muncul dari sifat istilah "perusahaan" yang berkembang. Perusahaan yang diperluas saat ini sering kali mencakup mitra, pemasok, dan pelanggan. Jika tujuannya adalah untuk mengintegrasikan perusahaan yang diperluas, maka perusahaan tersebut terdiri dari mitra, pemasok, dan pelanggan, serta unit bisnis internal.

Konsep model operasi perusahaan berguna untuk menentukan sifat dan ruang lingkup Arsitektur Perusahaan dalam suatu organisasi. Banyak organisasi dapat terdiri dari beberapa perusahaan, dan dapat mengembangkan dan memelihara sejumlah Arsitektur Perusahaan independen untuk mengatasi masing-masing. Perusahaan-perusahaan ini sering memiliki banyak kesamaan satu sama lain termasuk proses, fungsi, dan sistem informasinya, dan seringkali terdapat potensi besar untuk keuntungan yang lebih luas dalam penggunaan kerangka kerja arsitektur umum. Misalnya, kerangka kerja umum dapat memberikan dasar untuk pengembangan blok bangunan dan solusi umum, dan Repositori Arsitektur yang dapat dibagikan untuk integrasi dan penggunaan kembali model bisnis, desain, informasi, dan data.

Istilah "Perusahaan" dalam konteks "Arsitektur Perusahaan" dapat diterapkan baik untuk seluruh perusahaan, yang mencakup semua aktivitas dan kemampuan bisnisnya, informasi, dan teknologi yang membentuk seluruh infrastruktur dan tata kelola perusahaan, atau untuk satu atau area kepentingan yang lebih spesifik dalam perusahaan. Dalam kedua kasus, arsitektur melintasi banyak sistem, dan beberapa grup fungsional di dalam perusahaan.
Kebingungan sering muncul dari sifat istilah "perusahaan" yang berkembang. Perusahaan yang diperluas saat ini sering kali mencakup mitra, pemasok, dan pelanggan. Jika tujuannya adalah untuk mengintegrasikan perusahaan yang diperluas, maka perusahaan tersebut terdiri dari mitra, pemasok, dan pelanggan, serta unit bisnis internal.

Konsep model operasi perusahaan berguna untuk menentukan sifat dan ruang lingkup Arsitektur Perusahaan dalam suatu organisasi. Banyak organisasi dapat terdiri dari beberapa perusahaan, dan dapat mengembangkan dan memelihara sejumlah Arsitektur Perusahaan independen untuk mengatasi masing-masing. Perusahaan-perusahaan ini sering memiliki banyak kesamaan satu sama lain termasuk proses, fungsi, dan sistem informasinya, dan seringkali terdapat potensi besar untuk keuntungan yang lebih luas dalam penggunaan kerangka kerja arsitektur umum. Misalnya, kerangka kerja umum dapat memberikan dasar untuk pengembangan blok bangunan dan solusi umum, dan Repositori Arsitektur yang dapat dibagikan untuk integrasi dan penggunaan kembali model bisnis, desain, informasi, dan data.

##  Mengapa Enterprise Architecture dibutuhkan?

Tujuan dari Arsitektur Perusahaan adalah untuk mengoptimalkan di seluruh perusahaan warisan proses yang sering terfragmentasi (baik manual maupun otomatis) ke dalam lingkungan terintegrasi yang responsif terhadap perubahan dan mendukung penyampaian strategi bisnis.
CEO masa kini mengetahui bahwa pengelolaan dan eksploitasi informasi dan Transformasi Digital yang efektif adalah faktor kunci keberhasilan bisnis, dan sarana yang sangat diperlukan untuk mencapai keunggulan kompetitif. Arsitektur Perusahaan menjawab kebutuhan ini, dengan menyediakan konteks strategis untuk evolusi dan jangkauan kapabilitas digital dalam menanggapi kebutuhan lingkungan bisnis yang terus berubah.

Misalnya, perkembangan pesat media sosial, Internet of Things, dan komputasi awan telah secara radikal memperluas kapasitas perusahaan untuk menciptakan peluang pasar baru. Selain itu, Arsitektur Perusahaan yang baik memungkinkan Anda mencapai keseimbangan yang tepat antara transformasi bisnis dan efisiensi operasional yang berkelanjutan. Ini memungkinkan unit bisnis individu untuk berinovasi dengan aman dalam mengejar tujuan bisnis yang berkembang dan keunggulan kompetitif. Pada saat yang sama, Arsitektur Perusahaan memungkinkan kebutuhan organisasi dipenuhi dengan strategi terintegrasi yang memungkinkan sinergi terdekat di seluruh perusahaan dan seterusnya.

##  Apa manfaat dari Arsitektur Perusahaan?
Arsitektur Perusahaan yang efektif dapat membawa manfaat penting bagi organisasi. Manfaat khusus dari Arsitektur Perusahaan meliputi:

1. ■Operasi bisnis yang lebih efektif dan efisien:
* — Biaya operasi bisnis lebih rendah
* — Organisasi yang lebih gesit
* — Kemampuan bisnis yang dibagikan di seluruh organisasi
* — Biaya manajemen perubahan yang lebih rendah
* — Tenaga kerja yang lebih fleksibel
* — Peningkatan produktivitas bisnis

2. ■Operasi Transformasi Digital dan TI yang lebih efektif dan efisien:
* — Memperluas jangkauan efektif perusahaan melalui kemampuan digital
* — Membawa semua komponen perusahaan ke dalam lingkungan yang harmonis
* — Biaya pengembangan, dukungan, dan pemeliharaan perangkat lunak yang lebih rendah
* — Peningkatan portabilitas aplikasi
* — Peningkatan interoperabilitas dan manajemen sistem dan jaringan yang lebih mudah
* — Peningkatan kemampuan untuk mengatasi masalah penting di seluruh perusahaan seperti keamanan
* — Peningkatan dan pertukaran komponen sistem yang lebih mudah

3. ■Pengembalian yang lebih baik atas investasi yang ada, pengurangan risiko untuk investasi masa depan:
* — Mengurangi kompleksitas dalam bisnis dan TI
* — Pengembalian investasi maksimum dalam bisnis yang ada dan infrastruktur TI
* — Fleksibilitas untuk membuat, membeli, atau mengalihdayakan bisnis dan solusi TI
* — Mengurangi risiko secara keseluruhan dalam investasi baru dan biaya kepemilikannya

4. ■Pengadaan yang lebih cepat, sederhana, dan lebih murah:
* — Keputusan pembelian lebih sederhana, karena informasi yang mengatur pengadaan sudah tersedia dalam rencana yang koheren
* — Proses pengadaan lebih cepat — memaksimalkan kecepatan dan fleksibilitas pengadaan tanpa mengorbankan koherensi arsitektural
* — Kemampuan untuk mendapatkan sistem terbuka multi-vendor yang heterogen
* — Kemampuan untuk mengamankan lebih banyak kemampuan ekonomi

##  Apa yang secara khusus mendorong pengembangan Arsitektur Perusahaan?
Biasanya, persiapan untuk kebutuhan transformasi bisnis atau untuk perubahan infrastruktur radikal memulai tinjauan atau pengembangan Arsitektur Perusahaan. Seringkali orang kunci mengidentifikasi bidang perubahan yang diperlukan agar tujuan bisnis baru dapat dipenuhi. Orang-orang seperti itu biasanya disebut sebagai "pemangku kepentingan" dalam perubahan. Peran arsitek adalah untuk mengatasi masalah mereka dengan:

* ■Mengidentifikasi dan menyempurnakan persyaratan yang dimiliki pemangku kepentingan
* ■Mengembangkan pandangan arsitektur yang menunjukkan bagaimana perhatian dan persyaratan akan ditangani
* ■Menampilkan trade-off yang akan dilakukan dalam merekonsiliasi masalah yang berpotensi menimbulkan konflik dari berbagai pemangku kepentingan

Tanpa Arsitektur Perusahaan, sangat tidak mungkin semua perhatian dan persyaratan akan dipertimbangkan dan dipenuhi.

##  Apa itu framework arsitektur?

Kerangka kerja arsitektur adalah struktur dasar, atau kumpulan struktur, yang dapat digunakan untuk mengembangkan berbagai arsitektur yang berbeda. Itu harus menjelaskan metode untuk merancang keadaan target perusahaan dalam hal satu set blok bangunan, dan untuk menunjukkan bagaimana blok bangunan cocok satu sama lain. Itu harus berisi seperangkat alat dan menyediakan kosakata umum. Itu juga harus mencakup daftar standar yang direkomendasikan dan produk yang sesuai yang dapat digunakan untuk mengimplementasikan blok bangunan

##  Mengapa menggunakan standar TOGAF sebagai framework untuk Enterprise Architecture?

Standar TOGAF telah dikembangkan melalui upaya kolaboratif seluruh komunitas. Menggunakan hasil standar TOGAF dalam Arsitektur Perusahaan yang konsisten, mencerminkan kebutuhan pemangku kepentingan, menggunakan praktik terbaik, dan memberikan pertimbangan baik untuk persyaratan saat ini maupun kebutuhan bisnis yang dirasakan di masa mendatang.

Mengembangkan dan mempertahankan Arsitektur Perusahaan adalah proses yang kompleks secara teknis yang melibatkan banyak pemangku kepentingan dan proses pengambilan keputusan dalam organisasi. Standar TOGAF memainkan peran penting dalam menstandarkan dan mengurangi risiko proses pengembangan arsitektur. Standar TOGAF memberikan kerangka praktik terbaik untuk menambah nilai, dan memungkinkan organisasi membangun solusi yang dapat diterapkan dan ekonomis yang menangani masalah dan kebutuhan bisnis mereka.

##  Siapa yang akan mendapat manfaat dari penggunaan standar TOGAF?

Setiap organisasi yang melakukan, atau berencana untuk melakukan, pengembangan dan penerapan Arsitektur Perusahaan untuk mendukung transformasi bisnis akan mendapat manfaat dari penggunaan standar TOGAF.
Organisasi yang mencari Arus Informasi Tanpa Batas™dapat menggunakan standar TOGAF untuk mendefinisikan dan mengimplementasikan struktur dan proses untuk memungkinkan akses ke informasi terintegrasi di dalam dan di antara perusahaan.
Organisasi yang merancang dan mengimplementasikan Arsitektur Perusahaan menggunakan standar TOGAF dijamin akan memiliki desain dan spesifikasi pengadaan yang dapat memfasilitasi penerapan sistem terbuka, sehingga memungkinkan manfaat sistem terbuka dengan risiko yang lebih rendah.
***


# BAB 2. Konsep
##  2.1 Apa itu Standar TOGAF?

Standar TOGAF adalah kerangka kerja arsitektur. menyediakan metode dan alat untuk membantu dalam penerimaan, produksi, penggunaan, dan pemeliharaan Arsitektur Perusahaan, dan didasarkan pada model proses berulang yang didukung oleh praktik terbaik dan kumpulan aset arsitektur yang ada yang dapat digunakan kembali.

## 2.2 Apa itu Arsitektur dalam Konteks Standar TOGAF? 
###  ISO/IEC/IEEE 42010: 2011 mendefinisikan "arsitektur" sebagai:
"Konsep dasar atau sifat dari suatu sistem di lingkungannya diwujudkan dalam unsur-unsurnya, hubungan, dan prinsip-prinsip desain dan evolusi."

Standar TOGAF mencakup tetapi tidak secara ketat mematuhi terminologi ISO/IEC/IEEE 42010: 2011. Selain definisi "arsitektur" ISO/IEC/IEEE 42010: 2011, standar TOGAF mendefinisikan arti kedua tergantung pada konteksnya:

"Struktur komponen, keterkaitannya, dan prinsip serta pedoman yang mengatur desain dan evolusinya dari waktu ke waktu."

Standar TOGAF menganggap perusahaan sebagai suatu sistem dan berupaya mencapai keseimbangan antara mempromosikan konsep dan terminologi yang diambil dari standar yang relevan, dan terminologi yang diterima secara umum yang akrab bagi mayoritas pembaca TOGAF. Untuk lebih lanjut tentang terminologi, lihat bagian 3 dan Bagian IV,Bab 31.

##  2.3 Jenis Arsitektur Apa yang Dihadapi Standar TOGAF?
Ada empat domain arsitektur yang secara umum diterima sebagai himpunan bagian dari keseluruhan Arsitektur Perusahaan, yang kesemuanya dirancang untuk didukung oleh standar TOGAF:

* ■ **Arsitektur Bisnis** mendefinisikan strategi bisnis, tata kelola, organisasi, dan proses bisnis utama
* ■ **Arsitektur Data** menggambarkan struktur aset data logis dan fisik organisasi dan sumber daya manajemen data
* ■ **Arsitektur Aplikasi** menyediakan cetak biru untuk aplikasi individual yang akan digunakan, interaksinya, dan hubungannya dengan proses bisnis organisasi
* ■ **Arsitektur Teknologi** menjelaskan kemampuan perangkat lunak dan perangkat keras logis yang diperlukan untuk mendukung penerapan layanan bisnis, data, dan aplikasi; ini termasuk infrastruktur TI, middleware, jaringan, komunikasi, pemrosesan, standar, dll.
 
##  2.4 Metode Pengembangan Arsitektur
Metode Pengembangan Arsitektur TOGAF (ADM) menyediakan proses yang teruji dan dapat diulang untuk mengembangkan arsitektur. ADM termasuk membangun kerangka kerja arsitektur, mengembangkan konten arsitektur, transisi, dan mengatur realisasi arsitektur.

Semua aktivitas ini dilakukan dalam siklus iteratif dari definisi dan realisasi arsitektur berkelanjutan yang memungkinkan organisasi mengubah perusahaan mereka dengan cara yang terkendali sebagai respons terhadap tujuan dan peluang bisnis

###  Tahapan dalam ADM adalah sebagai berikut:
* ■ **Fase Pendahuluan** (_Preliminary Phase_) menjelaskan kegiatan persiapan dan inisiasi yang diperlukan untuk membuat Kemampuan Arsitektur termasuk penyesuaian kerangka kerja TOGAF dan definisi Prinsip Arsitektur
* ■ **Fase A: Visi Arsitektur** (_Architecture Vision_) menggambarkan fase awal dari siklus pengembangan arsitektur Ini mencakup informasi tentang menentukan ruang lingkup inisiatif pengembangan arsitektur, mengidentifikasi pemangku kepentingan, membuat Visi Arsitektur, dan mendapatkan persetujuan untuk melanjutkan pengembangan arsitektur.
* ■ **Fase B: Arsitektur Bisnis** (_Business Architecture_) menjelaskan tentang pengembangan Arsitektur Bisnis untuk mendukung Architecture Vision yang telah disepakati
* ■ **Fase C: Arsitektur Sistem Informasi** (_Information Systems Architectures_) menjelaskan tentang pengembangan Arsitektur Sistem Informasi untuk mendukung Architecture Vision yang telah disepakati
* ■ **Fase D: Arsitektur Teknologi** (_Technology Architecture_) menjelaskan perkembangan Arsitektur Teknologi untuk mendukung Architecture Vision yang telah disepakati
* ■ **Fase E: Peluang & Solusi** ( _Opportunities & Solutions_ ) melakukan perencanaan implementasi awal dan identifikasi kendaraan pengiriman untuk arsitektur yang ditentukan pada fase sebelumnya
* ■ **Fase F: Perencanaan Migrasi** ( _Migration Planning_ ) membahas cara berpindah dari Baseline ke Arsitektur Target dengan menyelesaikan Rencana Implementasi dan Migrasi yang terperinci
* ■ **Fase G: Tata Kelola Implementasi** (_Implementation Governance_) memberikan pengawasan arsitektur implementasi
* ■ **Fase H: Manajemen Perubahan Arsitektur** (_Architecture Change Management_) menetapkan prosedur untuk mengelola perubahan ke arsitektur baru
* ■ **Manajemen Persyaratan** (_Requirements Management_) memeriksa proses mengelola persyaratan arsitektur di seluruh ADM

## 2.5 Kiriman, Artefak, dan Blok Bangunan
Arsitek yang melaksanakan ADM akan menghasilkan sejumlah keluaran sebagai hasil dari upaya mereka, seperti alur proses, persyaratan arsitektur, rencana proyek, penilaian kepatuhan proyek, dll. Kerangka Konten Arsitektur TOGAF (lihat Bagian IV,Bab 29) menyediakan model struktural untuk konten arsitektural yang memungkinkan produk kerja utama didefinisikan, disusun, dan disajikan secara konsisten.

Kerangka Konten Arsitektur menggunakan tiga kategori berikut untuk menggambarkan jenis produk karya arsitektur dalam konteks penggunaan:

■ A **dapat dikirim (_deliverable_)**  adalah produk kerja yang ditentukan secara kontraktual dan pada gilirannya secara formal ditinjau, disetujui, dan ditandatangani oleh para pemangku kepentingan.

Kiriman mewakili keluaran proyek dan kiriman yang ada dalam bentuk dokumentasi biasanya akan diarsipkan pada penyelesaian proyek, atau dialihkan ke Repositori Arsitektur sebagai model referensi, standar, atau potret Lanskap Arsitektur pada suatu titik waktu.

■ Sebuah **artefak** merupakan produk karya arsitektur yang menggambarkan suatu aspek arsitektur.

Artefak umumnya diklasifikasikan sebagai katalog (daftar benda), matriks (menunjukkan hubungan antar benda), dan diagram (gambar benda). Contohnya termasuk katalog persyaratan, matriks interaksi bisnis, dan diagram kasus penggunaan. Pengiriman arsitektur dapat berisi banyak artefak dan artefak akan membentuk konten Repositori Arsitektur.

■ A **blok bangunan** (_building block_) mewakili komponen kemampuan perusahaan (berpotensi dapat digunakan kembali) yang dapat digabungkan dengan blok bangunan lain untuk menghadirkan arsitektur dan solusi
Blok bangunan dapat didefinisikan pada berbagai tingkat detail, tergantung pada tahap perkembangan arsitektur apa yang telah dicapai. Misalnya, pada tahap awal, sebuah blok bangunan dapat terdiri dari nama atau deskripsi garis besar. Nantinya, sebuah blok bangunan dapat diuraikan menjadi beberapa blok bangunan pendukung dan dapat disertai dengan spesifikasi lengkap. Blok bangunan dapat berhubungan dengan "arsitektur" atau "solusi".

— **Blok Bangunan Arsitektur **(_Architecture Building Blocks_) (ABB)biasanya menjelaskan kemampuan yang diperlukan dan membentuk spesifikasi Solution Building Blocks (SBB); misalnya, kemampuan layanan pelanggan mungkin diperlukan dalam suatu perusahaan, didukung oleh banyak SBB, seperti proses, data, dan perangkat lunak aplikasi

— **Blok Penyusun Solusi** (_Solution Building Blocks_) (SBB)mewakili komponen yang akan digunakan untuk mengimplementasikan kemampuan yang dibutuhkan; misalnya, jaringan adalah blok bangunan yang dapat dijelaskan melalui artefak pelengkap dan kemudian digunakan untuk merealisasikan solusi bagi perusahaan


![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/e33c0e77-d68d-4498-a391-39017c8ad98f)

**Gambar 2-1 Hubungan antara Kiriman, Artefak, dan Blok Bangunan**

Misalnya, Dokumen Definisi Arsitektur adalah hasil yang mendokumentasikan Deskripsi Arsitektur. Dokumen ini akan berisi sejumlah artefak pelengkap yang merupakan pandangan dari blok bangunan yang relevan dengan arsitektur. Misalnya, diagram alir proses (artefak) dapat dibuat untuk menggambarkan proses penanganan panggilan target (blok bangunan). Artefak ini juga dapat menjelaskan blok bangunan lainnya, seperti aktor yang terlibat dalam proses (misalnya, Perwakilan Layanan Pelanggan). Contoh hubungan antara kiriman, artefak, dan blok bangunan diilustrasikan dalam Gambar 29-2.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/865ce603-eb94-4d63-84b4-385ff5dd4691)

**Gambar 2-2 Contoh — Dokumen Definisi Arsitektur**

***
## 2.6 Kesinambungan Perusahaan

Standar TOGAF mencakup konsep Enterprise Continuum, yang menetapkan konteks yang lebih luas untuk seorang arsitek dan menjelaskan bagaimana solusi generik dapat dimanfaatkan dan dispesialisasikan untuk mendukung persyaratan organisasi individual. Enterprise Continuum adalah tampilan Repositori Arsitektur yang menyediakan metode untuk mengklasifikasikan arsitektur dan artefak solusi saat mereka berevolusi dari Arsitektur Dasar generik menjadi Arsitektur Khusus Organisasi. Rangkaian Perusahaan terdiri dari dua konsep yang saling melengkapi: Rangkaian Arsitektur dan Rangkaian Solusi.

Tinjauan tentang struktur dan konteks untuk Enterprise Continuum ditampilkan di Gambar 2-3.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/0d5ef944-928c-43a1-8cf3-15c1c8ef7b43)

**Gambar 2-3 Kontinuum Perusahaan**
***
## 2.7 Repositori Arsitektur

Mendukung Enterprise Continuum adalah konsep Repositori Arsitektur yang dapat digunakan untuk menyimpan berbagai kelas keluaran arsitektur pada berbagai tingkat abstraksi, yang dibuat oleh ADM. Dengan cara ini, standar TOGAF memfasilitasi pemahaman dan kerja sama antara pemangku kepentingan dan praktisi di berbagai tingkatan.

Melalui Enterprise Continuum dan Architecture Repository, arsitek didorong untuk memanfaatkan semua sumber daya dan aset arsitektur lain yang relevan dalam mengembangkan Arsitektur Khusus Organisasi.

Dalam konteks ini, TOGAF ADM dapat dianggap menggambarkan siklus hidup proses yang beroperasi di berbagai tingkatan dalam organisasi, beroperasi dalam kerangka kerja tata kelola holistik dan menghasilkan keluaran yang selaras yang berada dalam Repositori Arsitektur. Enterprise Continuum memberikan konteks yang berharga untuk memahami model arsitektur: ini menunjukkan blok bangunan dan hubungannya satu sama lain, serta kendala dan persyaratan pada siklus pengembangan arsitektur.

Struktur Repositori Arsitektur TOGAF ditunjukkan pada Gambar 2-4.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/cd6995c0-58c6-4fd5-a81b-c7fe3cb06b09)

**Gambar 2-4 Struktur Repositori Arsitektur TOGAF**

Komponen utama dalam **Architecture Repository** adalah sebagai berikut:
* Metamodel Arsitektur (_Architecture Metamodel_) menjelaskan aplikasi kerangka kerja arsitektur yang disesuaikan secara organisasi, termasuk metamodel untuk konten arsitektur
* Kemampuan Arsitektur (_Architecture Capability_) mendefinisikan parameter, struktur, dan proses yang mendukung tata kelola Repositori Arsitektur
* Lanskap Arsitektur (_Architecture Landscape_) adalah representasi arsitektural dari aset yang digunakan dalam perusahaan yang beroperasi pada titik waktu tertentu — lanskap kemungkinan ada pada berbagai tingkat abstraksi untuk menyesuaikan dengan tujuan arsitektur yang berbeda
* Basis Informasi Standar ( _Standards Information Base_) (SIB) menangkap standar yang harus dipatuhi oleh arsitektur baru, yang dapat mencakup standar industri, produk dan layanan pilihan dari pemasok, atau layanan bersama yang sudah digunakan dalam organisasi
* Perpustakaan Referensi (_Reference Library_) menyediakan pedoman, template, pola, dan bentuk bahan referensi lainnya yang dapat dimanfaatkan untuk mempercepat pembuatan arsitektur baru untuk perusahaan
* Catatan Tata Kelola (_Governance Log_) memberikan catatan aktivitas tata kelola di seluruh perusahaan
* Repositori Persyaratan Arsitektur (_Architecture Requirements Repository_) memberikan pandangan tentang semua persyaratan arsitektur resmi yang telah disetujui oleh Dewan Arsitektur
* Lanskap Solusi (_Solutions Landscape_) menyajikan representasi arsitektur dari SBB yang mendukung Lanskap Arsitektur yang telah direncanakan atau diterapkan oleh perusahaan

***
## 2.8 Membangun dan Memelihara Kapabilitas Arsitektur Perusahaan

Untuk melaksanakan aktivitas arsitektur secara efektif dalam suatu perusahaan, perlu menempatkan kemampuan bisnis yang sesuai untuk arsitektur, melalui struktur organisasi, peran, tanggung jawab, keterampilan, dan proses. Tinjauan Kemampuan Arsitektur TOGAF ditampilkan di Gambar 2-5.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/48b1fcd9-ae8d-4ff5-bd8c-4e67b62930dc)

**Gambar 2-5 Tinjauan Kemampuan Arsitektur TOGAF ( _TOGAF Architecture Capability Overview_ )**

***
## 2.9 Membangun Kemampuan Arsitektur sebagai Entitas Operasional 

Kemampuan Bidang Yang di perlukan dalam praktek Arsitektur Perusahaan sebagai berikut:
* Manajemen keuangan
* Manajemen kinerja
* Manajemen Pelayanan
* Manajemen Risiko (lihat Bagian A.54)
* Pengelolaan sumber daya
* Komunikasi dan Manajemen Pemangku Kepentingan (lihat Bagian 3.33)
* Manajemen mutu
* Manajemen Pemasok (lihat Bagian A.60)
* Manajemen Konfigurasi (lihat Bagian A.7)
* Manajemen Lingkungan

Inti dari gagasan mengoperasikan arsitektur yang berkelanjutan adalah pelaksanaan tata kelola yang terdefinisi dengan baik dan efektif, di mana semua aktivitas arsitektural yang signifikan dikendalikan dan diselaraskan dalam satu kerangka kerja.

Karena tata kelola telah menjadi persyaratan yang semakin terlihat untuk manajemen organisasi, penyertaan tata kelola dalam standar TOGAF menyelaraskan kerangka kerja dengan praktik terbaik bisnis saat ini dan juga memastikan tingkat visibilitas, panduan, dan kontrol yang akan mendukung semua persyaratan dan kewajiban pemangku kepentingan arsitektur.

Manfaat Tata Kelola Arsitektur antara lain:
* Peningkatan transparansi akuntabilitas, dan pendelegasian wewenang yang terinformasi
* Manajemen risiko yang terkendali
* Perlindungan basis aset yang ada melalui memaksimalkan penggunaan kembali komponen arsitektur yang ada
Kontrol proaktif, pemantauan, dan mekanisme manajemen
* Penggunaan ulang proses, konsep, dan komponen di semua unit bisnis organisasi■Penciptaan nilai melalui pemantauan, pengukuran, evaluasi, dan umpan balik
* Peningkatan visibilitas yang mendukung proses internal dan persyaratan pihak eksternal; khususnya, peningkatan visibilitas pengambilan keputusan di tingkat yang lebih rendah memastikan pengawasan pada tingkat yang sesuai dalam perusahaan terhadap keputusan yang mungkin memiliki konsekuensi strategis yang luas bagi organisasi
* Nilai pemegang saham yang lebih besar; khususnya, Arsitektur Perusahaan semakin mewakili kekayaan intelektual inti perusahaan — penelitian telah menunjukkan korelasi antara peningkatan nilai pemegang saham dan perusahaan yang dikelola dengan baik
* Terintegrasi dengan proses dan metodologi yang ada dan melengkapi fungsionalitas dengan menambahkan kemampuan kontrol

Detail lebih lanjut tentang membangun Kemampuan Arsitektur Perusahaan diberikan di Bagian VI,Bab 39.

***
## 2.10 Menggunakan Standar TOGAF dengan Framework 

Dalam semua kasus, diharapkan arsitek akan mengadaptasi dan membangun kerangka kerja TOGAF untuk menentukan metode yang disesuaikan yang diintegrasikan ke dalam proses dan struktur organisasi perusahaan. Penyesuaian arsitektur ini mungkin termasuk mengadopsi elemen dari kerangka kerja arsitektur lain, atau mengintegrasikan metode TOGAF dengan kerangka kerja standar lain atau praktik terbaik, seperti ITIL®, CMMI®, COBIT®, PANGERAN2®, PMBOK®, dan MSP®. Mungkin juga termasuk mengadopsi bahan referensi dari Perpustakaan TOGAF, seperti IT4IT™Arsitektur Referensi. Pedoman mengadaptasi TOGAF ADM sedemikian rupa diberikan pada Bagian II, Bagian 4.3.

Sebagai kerangka umum dan metode untuk Arsitektur Perusahaan, standar TOGAF menyediakan kemampuan dan lingkungan kolaboratif untuk berintegrasi dengan kerangka kerja lain. Organisasi dapat sepenuhnya memanfaatkan domain bisnis vertikal, area teknologi horizontal (seperti keamanan atau pengelolaan), atau area aplikasi (seperti e-Commerce) untuk menghasilkan kerangka Arsitektur Perusahaan yang kompetitif yang memaksimalkan peluang bisnis mereka

***

# BAB 3 Definisi

## 3.1 Abstraksi (Abstraction)
Teknik memberikan deskripsi yang diringkas atau digeneralisasikan dari konten yang terperinci dan kompleks.

Catatan: Abstraksi, seperti dalam "tingkat abstraksi", juga dapat berarti memberikan fokus untuk analisis yang berkaitan dengan tingkat detail atau abstraksi yang konsisten dan umum. Abstraksi dalam pengertian ini biasanya digunakan dalam arsitektur untuk memungkinkan tingkat definisi dan pemahaman yang konsisten untuk dicapai di setiap area arsitektur untuk mendukung komunikasi dan pengambilan keputusan yang efektif. Ini sangat berguna ketika berhadapan dengan arsitektur besar dan kompleks karena memungkinkan masalah yang relevan diidentifikasi sebelum detail lebih lanjut dicoba.

## 3.2 Aktor (Actor)
Seseorang, organisasi, atau sistem yang memiliki satu atau lebih peran yang memulai atau berinteraksi dengan aktivitas; misalnya, perwakilan penjualan yang melakukan perjalanan untuk mengunjungi pelanggan. Aktor mungkin internal atau eksternal organisasi.

Catatan:Dalam industri otomotif, pabrikan peralatan asli akan dianggap sebagai aktor oleh dealer otomotif yang berinteraksi dengan aktivitas rantai pasokannya

## 3.3 Arsitektur Aplikasi (Application Architecture)
Deskripsi struktur dan interaksi aplikasi sebagai kelompok kemampuan yang menyediakan fungsi bisnis utama dan mengelola aset data.

Catatan:Arsitektur Aplikasi dijelaskan di Bagian II,Bab 10.

## 3.4 Komponen Aplikasi (Application Component)
Enkapsulasi fungsionalitas aplikasi yang diselaraskan dengan struktur implementasi, yang bersifat modular dan dapat diganti. Itu merangkum perilaku dan datanya, menyediakan layanan, dan membuatnya tersedia melalui antarmuka.

Catatan : Misalnya, aplikasi bisnis seperti sistem akuntansi, penggajian, atau CRM.
Komponen aplikasi biasanya memelihara komponen data. Ini diaktifkan oleh layanan teknologi yang disediakan oleh komponen teknologi.

## 3.5 Platform Aplikasi (Application Platform)
Kumpulan komponen teknologi perangkat keras dan perangkat lunak yang menyediakan layanan yang digunakan untuk mendukung aplikasi.

## 3.6 Gaya Arsitektur (Architectural Style)
Kombinasi ciri khas yang terkait dengan konteks spesifik di mana arsitektur dilakukan atau diekspresikan; kumpulan prinsip dan karakteristik yang mengarahkan atau membatasi bagaimana arsitektur terbentuk.

## 3.7 Arsitektur (Architecture)
1. Konsep dasar atau sifat suatu sistem di lingkungannya yang diwujudkan dalam elemen, hubungan, dan prinsip desain dan evolusinya. (Sumber: ISO/IEC/IEEE 42010: 2011)
2. Struktur komponen, keterkaitannya, dan prinsip serta pedoman yang mengatur desain dan evolusinya dari waktu ke waktu.

## 3.8 Blok Bangunan Arsitektur (Architecture Building Block) (ABB)
Sebuah konstituen dari model arsitektur yang menggambarkan satu aspek dari keseluruhan model. Lihat juga Bagian 3.23.

## 3.9 Rangkaian Arsitektur (Architecture Continuum)
Bagian dari Kesinambungan Perusahaan. Repositori elemen arsitektur dengan detail dan spesialisasi yang meningkat.

Catatan : Rangkaian ini dimulai dengan definisi dasar seperti model referensi, strategi inti, dan blok bangunan dasar. Dari sana ia membentang ke Arsitektur Industri dan sampai ke Arsitektur Khusus Organisasi.















***

# Referenced Documents

The following documents are referenced in the TOGAF standard:
* ■  AGuide to the Project Management Body of Knowledge (PMBOK®) Guide), Project Management Institute; refer to www.pmi.org/pmbok-guide-standards
* ■  AMethod for Identifying Process Re-Use Opportunities to Enhance the Operating Model, M. de Vries, A. van der Merwe, P. Kotze, A. Gerber, in proceedings of the 2011 IEEE International Conference on Industrial Engineering and Engineering Management (IEEM)
* ■  Analysis Patterns — Reusable Object Models, M. Fowler, ISBN: 0-201-89542-0, Addison-Wesley
* ■  ANSI/IEEE Std 1471-2000: Systems and Software Engineering — Recommended Practice for Architectural Description of Software-intensive Systems
* ■ A Pattern Language: Towns, Buildings, Construction, Christopher Alexander, ISBN: 0-19-501919-9, Oxford University Press, 1979
* ■ Business Capabilities, an Open Group Guide, March 2016 (G161), published by The Open Group; refer to www.opengroup.org/library/g161
* ■ Business Motivation Model™ (BMM™), Object Management Group (OMG); refer to www.omg.org/spec/BMM/About-BMM
* ■ Business Transformation Enablement Program (BTEP), Canadian Government; refer to www.tbssct. gc.ca/btep-pto/index_e.asp
* ■ Business Process Modeling Notation™ (BPMN™) Specification, Object Management Group (OMG); refer to www.bpmn.org
* ■ Control Objectives for Information and related Technology (COBIT®), Version 4.0, IT Governance Institute, 2005
* ■ Corporate Governance, Ranami Naidoo, ISBN: 1-919-903-0086, Double Storey, 2002
* ■ Design Patterns: Elements of Reusable Object-Oriented Software, Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides, ISBN: 0-201-63361-2, Addison-Wesley, October 1994
* ■ Enterprise Architecture as Strategy, Jeanne Ross, Peter Weill, David C. Robertson, ISBN: 1-59139-839-8, Harvard Business School Press, 2006
* ■ Enterprise Architecture Capability Maturity Model (ACMM), Version 1.2, United States Department of Commerce, December 2007
* ■ Enterprise Architecture Maturity Model, Version 1.3, National Association of State CIOs (NASCIO), December 2003
* ■ Enterprise Architecture Planning (EAP): Developing a Blueprint for Data, Applications, and Technology, Steven H. Spewak, Steven C. Hill, ISBN: 0-47-159985-9, John Wiley & Sons, 1993

* ■ Exploring Synergies between TOGAF® and Frameworx, White Paper, May 2011 (W114), published by The Open Group; refer to www.opengroup.org/library/w114
* ■ Headquarters Air Force Principles for Information Management, US Air Force, June 29, 1998
* ■ Integrating Risk and Security within a TOGAF® Enterprise Architecture, an Open Group Guide, January 2016 (G152), published by The Open Group; refer to www.opengroup.org/library/g152
* ■ Integrating the TOGAF® Standard with the BIAN Service Landscape, White Paper, October 2013 (W135), published by The Open Group; refer to www.opengroup.org/library/w135
* ■ ISO/IEC 20000: 2011, Information Technology — Service Management
* ■ ISO/IEC/IEEE 15288: 2015, Systems and Software Engineering — System Life Cycle Processes
* ■ ISO/IEC/IEEE 42010: 2011, Systems and Software Engineering — Architecture Description
* ■ IT Portfolio Management Facility™ (ITPMF™) Specification, Object Management Group (OMG); refer to www.omg.org/spec/ITPMF
* ■ Merriam-Webster Collegiate Dictionary, Merriam-Webster, English Language, 11th Edition, April 2008, ISBN-10: 0877798095, ISBN-13: 978-0877798095; refer to www.merriam-webster.com
* ■ Model-Driven Architecture® (MDA®) Specification, Object Management (OMG); refer to www.omg.org/mda
* ■ OECD Principles of Corporate Governance, Organization for Economic Co-operation and Development, December 2001; refer to www.oecd.org
* ■ Organigraphs: Drawing How Companies Really Work, H. Mintzberg and L. Van der Heyden, Harvard Business Review, October 1999; refer to https://hbr.org/1999/09/organigraphs-drawinghow- companies-really-work
* ■ Pattern-Oriented Software Architecture: A System of Patterns, F. Buschmann, R. Meunier, H. Rohnert, P. Sommerlad, M. Stal, ISBN: 0-471-95869-7, John Wiley & Sons, 1996
* ■ Patterns and Software: Essential Concepts and Terminology, Brad Appleton, 2000; refer to www.bradapp.com/docs/patterns-intro.html
* ■ Re-usable Asset Specification (RAS), Version 2.2, Object Management Group (OMG), November 2005; refer to www.omg.org/spec/RAS
* ■ Service Component Architecture (SCA) Specification, developed by the Open Service Oriented Architecture (OSOA) collaboration; refer to www.oasis-opencsa.org/sca
* ■ Service Data Objects (SDO) Specification, developed by the Open Service Oriented Architecture (OSOA) collaboration; refer to www.oasis-opencsa.org/sdo
* ■ Software Processing Engineering Metamodel (SPEM™) Specification, Version 2.0, Object Management Group (OMG), April 2008; refer to www.omg.org/spec/SPEM
* ■ Systems Modeling Language™ (SysML®), Object Management Group (OMG); refer to www.sysml.org
* ■ The Art of Systems Architecting, Eberhardt Rechtin, Mark W. Maier, 2000
* ■ The Open Group IT4IT™ Reference Architecture, Version 2.1, an Open Group Standard, January 2017 (C171), published by The Open Group; refer to www.opengroup.org/library/c171
* ■ The Oregon Experiment, Christopher Alexander, ISBN: 0-19-501824-9, Oxford University Press, 1975
* ■ The Timeless Way of Building, Christopher Alexander, ISBN: 0-19-502402-8, Oxford University
Press, 1979

* TOGAF® 9 and DoDAF 2.0, White Paper, July 2010 (W105), published by The Open Group; refer to www.opengroup.org/library/w105
* ■ TOGAF® and SABSA® Integration, White Paper, October 2011 (W117), published by The Open Group; refer to www.opengroup.org/library/w117
* ■ TOGAF® Series Guide: Business Scenarios, September 2017 (G176), published by The Open Group; refer to www.opengroup.org/library/g176
* ■ TOGAF® Series Guide: The TOGAF Integrated Information Infrastructure Reference Model (IIIRM): An Architected Approach to Boundaryless Information Flow™, November 2017 (G179), published by The Open Group; refer to www.opengroup.org/library/g179
* ■ TOGAF® Series Guide: The TOGAF Technical Reference Model (TRM), September 2017 (G175), published by The Open Group; refer to www.opengroup.org/library/g175
* ■ TOGAF® Series Guide: Using the TOGAF® Framework to Define and Govern Service-Oriented Architectures, September 2017 (G174), published by The Open Group; refer to www.opengroup.org/library/g174
* ■ TOGAF® Series Guide: Value Streams, October 2017 (G178), published by The Open Group; refer to www.opengroup.org/library/g178
* ■ UML Profile and Metamodel for Services (UPMS) RFP (OMG soa/2006-09-09), Object Management Group (OMG), June 2007
* ■ Unified Modeling Language™ (UML®) Specification, Object Management Group (OMG); refer to www.uml.org The following websites provide useful reference material:
* ■ The Cloud Computing Design Patterns community website (refer to www.cloudpatterns.org)
* ■ The Information Technology Governance Institute: www.isaca.org/About-ISACA/IT-Governance- Institute This website has many resources that can help with corporate assessment of both IT and governance in general.
* ■ The Patterns Home Page: hillside.net/patterns This website is hosted by The Hillside Group and provides information about patterns, links to online patterns, papers, and books dealing with patterns, and patterns-related mailing lists.
* ■ The Patterns-Discussion FAQ: g.oswego.edu/dl/pd-FAQ/pd-FAQ.html This website is maintained by Doug Lea and provides a thorough and highly readable FAQ about patterns.
* ■ The SOA Patterns community website (refer to www.soapatterns.org/), dedicated to the ongoing
* development and expansion of the SOA design pattern catalog
* ■ The Volere website has a useful list of leading requirements tools www.volere.co.uk/tools.htm

