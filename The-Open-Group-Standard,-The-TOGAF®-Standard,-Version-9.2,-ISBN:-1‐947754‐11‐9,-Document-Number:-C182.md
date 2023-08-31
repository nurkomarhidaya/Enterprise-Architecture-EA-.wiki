# Bagian 1
# BAB 1 Introduction

Mengutip dari **The Open Group Standard, The TOGAF® Standard, Version 9.2, ISBN: 1-947754-11-9, Document Number: C182**

Standar TOGAF adalah kerangka kerja untuk Arsitektur Perusahaan. Ini dapat digunakan secara bebas oleh organisasi mana pun yang ingin mengembangkan Arsitektur Perusahaan untuk digunakan dalam organisasi itu (lihat Bagian 1.4.1).

TOGAF®standar adalah kerangka kerja konsensus industri terbuka untuk Arsitektur Perusahaan. Ini adalah kerangka kerja dasar, yang berarti dapat diterapkan pada pengembangan segala jenis arsitektur dalam konteks apa pun. Kerangka dasar ini dilengkapi dengan _The Open Group TOGAF Library_, portofolio materi panduan yang luas dan berkembang, memberikan panduan praktis dalam penerapan kerangka TOGAF dalam konteks tertentu.

Standar TOGAF dikembangkan dan dikelola oleh anggota The Open Group, yang bekerja dalam Forum Arsitektur (www.opengroup.org/arsitektur). Pengembangan asli TOGAF Versi 1 pada tahun 1995 didasarkan pada Kerangka Kerja Arsitektur Teknis untuk Manajemen Informasi (TAFIM), yang dikembangkan oleh Departemen Pertahanan AS (DoD). DoD memberikan izin dan dorongan eksplisit kepada The Open Group untuk menciptakan Versi 1 dari standar TOGAF dengan mengembangkan TAFIM, yang merupakan hasil dari upaya pengembangan selama bertahun-tahun dan investasi Pemerintah AS yang bernilai jutaan dolar.



# 1.1 Struktur Dokumen TOGAF (Structure of this Document)
Struktur dokumen ini mencerminkan struktur dan isi Kemampuan Arsitektur dalam suatu perusahaan, 

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/814e2380-4bc0-4d87-bcbc-135e110f12bc)

Gambar 1-1 Struktur Standar TOGAF

## Ada enam bagian dari dokumen ini:

1. **BAGIAN I** (Pengantar (_Introduction_)) Bagian ini memberikan pengantar tingkat tinggi untuk konsep kunci Arsitektur Perusahaan dan khususnya pendekatan TOGAF. Ini berisi definisi istilah yang digunakan di seluruh standar ini.
2. **BAGIAN II** (Metode Pengembangan Arsitektur (_Architecture Development Method_)) Bagian ini merupakan inti dari framework TOGAF. Ini menjelaskan Metode Pengembangan Arsitektur TOGAF (ADM) — pendekatan langkah demi langkah untuk mengembangkan Arsitektur Perusahaan.
3. **BAGIAN III** (Panduan & Teknik ADM (_ADM Guidelines & Techniques_))) Bagian ini berisi kumpulan pedoman dan teknik yang tersedia untuk digunakan dalam menerapkan pendekatan TOGAF dan TOGAF ADM. Panduan dan teknik tambahan tersedia di Perpustakaan TOGAF.
4. **BAGIAN IV** (Kerangka Konten Arsitektur(_Architecture Content Framework_))) Bagian ini menjelaskan kerangka konten TOGAF, termasuk metamodel terstruktur untuk artefak arsitektural, penggunaan Architecture Building Blocks (ABBs) yang dapat digunakan kembali, dan ikhtisar tentang penyampaian arsitektur tipikal.
5. **BAGIAN V** (Enterprise Continuum & Tools _(Enterprise Continuum & Tools_))) Bagian ini membahas taksonomi yang tepat dan alat untuk mengkategorikan dan menyimpan output dari aktivitas arsitektur dalam suatu perusahaan.
6. **BAGIAN VI** (Kerangka Kemampuan Arsitektur (_Architecture Capability Framework_)) Bagian ini membahas organisasi, proses, keterampilan, peran, dan tanggung jawab yang diperlukan untuk membangun dan mengoperasikan fungsi arsitektur dalam suatu perusahaan.
***

# 1.2 Struktur Perpustakaan TOGAF (Structure of the TOGAF Library)

Standar ini dilengkapi dengan portofolio bahan panduan, yang dikenal sebagai Perpustakaan TOGAF, untuk mendukung aplikasi praktis dari pendekatan TOGAF. Perpustakaan TOGAF adalah perpustakaan referensi yang berisi pedoman, template, pola, dan bentuk bahan referensi lainnya untuk mempercepat pembuatan arsitektur baru untuk perusahaan. Perpustakaan TOGAF dikelola di bawah tata kelola The Open Group Architecture Forum.

Sumber daya perpustakaan disusun menjadi empat bagian:
* Bagian 1. Dokumen Yayasan (Foundation Documents)
* Bagian 2. Pedoman dan Teknik Umum (Generic Guidance and Techniques)
* Bagian 3. Pedoman dan Teknik Khusus Industri (Industry-Specific Guidance and Techniques)
* Bagian 4. Pedoman dan Teknik Khusus Organisasi (Organization-Specific Guidance and Techniques)

Di mana sumber daya di dalam Perpustakaan berlaku untuk penerapan Metode Pengembangan Arsitektur TOGAF (Architecture Development Method)(ADM) dan membuat referensi eksplisit ke "anchor points" dalam standar TOGAF, mereka diklasifikasikan di dalam Perpustakaan sebagai dokumen yang Bergantungan. Sumber daya yang memberikan panduan tentang cara menggunakan fitur yang dijelaskan dalam standar diklasifikasikan sebagai Dokumen Pendukung. Sumber daya yang terkait dengan Arsitektur Perusahaan secara umum, dan yang tidak membuat referensi khusus ke standar TOGAF, diklasifikasikan sebagai dokumen Umum EA.

***

# 1.3  Tinjauan Eksekutif (Executive Overview)
Bagian ini memberikan tinjauan eksekutif tentang Enterprise Architecture, konsep dasar tentang apa itu (bukan hanya nama lain untuk Arsitektur TI), dan mengapa diperlukan. dan memberikan ringkasan manfaat membangun Enterprise Architecture dan mengadopsi pendekatan TOGAF untuk mencapainya.

##  Apa itu perusahaan (enterprise)?
Standar TOGAF menganggap "perusahaan" sebagai kumpulan organisasi yang memiliki tujuan bersama.
Misalnya, suatu perusahaan dapat berupa:
* Seluruh perusahaan atau divisi dari perusahaan
* Instansi pemerintah atau satu departemen pemerintah
* Rantai organisasi yang jauh secara geografis dihubungkan bersama oleh kepemilikan bersama
* Sekelompok negara atau pemerintah bekerja sama untuk menciptakan pengiriman atau infrastruktur yang umum atau dapat dibagikan
* Kemitraan dan aliansi bisnis yang bekerja sama, seperti konsorsium atau rantai pasokan

Istilah "Perusahaan" dalam konteks "Enterprise Architecture" dapat diterapkan baik untuk seluruh perusahaan, yang mencakup semua aktivitas dan kemampuan bisnisnya, informasi, dan teknologi yang membentuk seluruh infrastruktur dan tata kelola perusahaan, atau untuk satu atau area kepentingan yang lebih spesifik dalam perusahaan. Dalam beberapa case, arsitektur melintasi banyak sistem, dan beberapa grup fungsional di dalam perusahaan.

Kebingungan sering muncul dari sifat istilah "perusahaan" yang berkembang. Perusahaan yang diperluas saat ini sering kali mencakup mitra, pemasok, dan pelanggan. Jika tujuannya adalah untuk mengintegrasikan perusahaan yang diperluas, maka perusahaan tersebut terdiri dari mitra, pemasok, dan pelanggan, serta unit bisnis internal.

Konsep model operasi perusahaan berguna untuk menentukan sifat dan ruang lingkup Arsitektur Perusahaan dalam suatu organisasi. Banyak organisasi dapat terdiri dari beberapa perusahaan, dan dapat mengembangkan dan memelihara sejumlah Arsitektur Perusahaan independen untuk mengatasi masing-masing. Perusahaan-perusahaan ini sering memiliki banyak kesamaan satu sama lain termasuk proses, fungsi, dan sistem informasinya, dan seringkali terdapat potensi besar untuk keuntungan yang lebih luas dalam penggunaan kerangka kerja arsitektur umum. Misalnya, kerangka kerja umum dapat memberikan dasar untuk pengembangan blok bangunan dan solusi umum, dan Repositori Arsitektur yang dapat dibagikan untuk integrasi dan penggunaan kembali model bisnis, desain, informasi, dan data.

##  Mengapa Enterprise Architecture dibutuhkan? ( Why is an Enterprise Architecture needed? )

Tujuan dari Enterprise Architecture adalah untuk mengoptimalkan seluruh proses pada perusahaan yang sering terfragmentasi (baik manual maupun otomatis) ke dalam lingkungan dan terintegrasi serta responsif terhadap perubahan dan mendukung penyampaian strategi bisnis perusahaan.

CEO masa kini mengetahui bahwa pengelolaan dan eksploitasi informasi dan Transformasi Digital yang efektif adalah faktor kunci keberhasilan bisnis, dan sarana yang sangat diperlukan untuk mencapai keunggulan kompetitif. Arsitektur Perusahaan menjawab kebutuhan ini, dengan menyediakan konteks strategis untuk evolusi dan jangkauan kapabilitas digital dalam menanggapi kebutuhan lingkungan bisnis yang terus berubah.

Misalnya, perkembangan pesat media sosial, Internet of Things, dan Cloud Computing telah secara radikal memperluas kapasitas perusahaan untuk menciptakan peluang pasar baru. Selain itu, Enterprise Architecture yang baik memungkinkan untuk mencapai keseimbangan yang tepat antara transformasi bisnis dan efisiensi operasional yang berkelanjutan. sehingga memungkinkan unit bisnis individu dapat berinovasi dengan aman dalam mengejar tujuan bisnis yang berkembang dan keunggulan yang kompetitif.
Pada saat yang sama, Enterprise Architecture memungkinkan kebutuhan organisasi dipenuhi dengan strategi terintegrasi yang memungkinkan sinergi terdekat di seluruh komponen perusahaan.


**>>>>>> 4 Manfaat dari Enterprise Arsitektur ?**

##  Apa manfaat dari Arsitektur Perusahaan? (What are the benefits of an Enterprise Architecture?)
Arsitektur Perusahaan yang efektif dapat membawa manfaat penting bagi organisasi. Manfaat khusus dari Enterprise Architecture meliputi:

**1. Operasional bisnis yang lebih efektif dan efisien:**
* Biaya operasi bisnis lebih rendah
* Organisasi yang lebih gesit
* Kemampuan bisnis yang dibagikan di seluruh organisasi
* Biaya manajemen perubahan yang lebih rendah
* Tenaga kerja yang lebih fleksibel
* Peningkatan produktivitas bisnis

**2. Operasional Transformasi Digital dan TI yang lebih efektif dan efisien:**
* Memperluas jangkauan efektif perusahaan melalui kemampuan digital
* Membawa semua komponen perusahaan ke dalam lingkungan yang harmonis
* Biaya pengembangan, dukungan, dan pemeliharaan perangkat lunak yang lebih rendah
* Peningkatan portabilitas aplikasi
* Peningkatan interoperabilitas dan manajemen sistem dan jaringan yang lebih mudah
* Peningkatan kemampuan untuk mengatasi masalah penting di seluruh perusahaan seperti keamanan
* Peningkatan dan pertukaran komponen sistem yang lebih mudah

**3. Pengembalian yang lebih baik atas investasi yang ada, pengurangan risiko untuk investasi masa depan:**
* Mengurangi kompleksitas dalam bisnis dan TI
* Pengembalian investasi maksimum dalam bisnis yang ada dan infrastruktur TI
* Fleksibilitas untuk membuat, membeli, atau mengalihdayakan bisnis dan solusi TI
* Mengurangi risiko dalam berinvestasi baru dan biaya kepemilikannya

**4. Pengadaan yang lebih cepat, sederhana, dan lebih murah:**
* Keputusan pembelian lebih sederhana, karena informasi yang mengatur pengadaan sudah tersedia dalam rencana yang koheren
* Proses pengadaan lebih cepat — memaksimalkan kecepatan dan fleksibilitas pengadaan tanpa mengorbankan koherensi arsitektural
* Kemampuan untuk mendapatkan sistem terbuka multi-vendor yang heterogen
* Kemampuan untuk mengamankan lebih banyak kemampuan ekonomi

##  Apa yang secara khusus mendorong pengembangan Enterprise Architecture ?
_What specifically would prompt the development of an Enterprise Architecture_?

Persiapan untuk pemenuhan kebutuhan transformasi bisnis , tinjauan perubahan infrastruktur dan pengembangan Arsitektur Perusahaan. Seringkali orang kunci  mengidentifikasi bidang-bidang perubahan yang diperlukan agar tujuan bisnis baru dapat dipenuhi. Orang-orang seperti itu biasanya disebut sebagai "pemangku kepentingan" dalam perubahan. Peran arsitek adalah untuk mengatasi masalah mereka dengan:

* Mengidentifikasi dan menyempurnakan persyaratan yang dimiliki pemangku kepentingan
* Mengembangkan pandangan arsitektur yang menunjukkan bagaimana perhatian dan persyaratan akan ditangani
* Menampilkan trade-off yang akan dilakukan dalam merekonsiliasi masalah yang berpotensi menimbulkan konflik dari berbagai pemangku kepentingan

Tanpa Arsitektur Perusahaan, sangat tidak mungkin semua perhatian dan persyaratan akan dipertimbangkan dan dipenuhi.

##  Apa itu framework arsitektur?
_What is an architecture framework?_

Kerangka kerja arsitektur adalah struktur dasar, atau kumpulan struktur, yang dapat digunakan untuk mengembangkan berbagai arsitektur yang berbeda. Itu harus menjelaskan metode untuk merancang keadaan target perusahaan dalam hal satu set blok bangunan (set of building blocks), dan untuk menunjukkan bagaimana blok bangunan cocok satu sama lain. Itu harus berisi seperangkat alat dan menyediakan kosakata umum. Itu juga harus mencakup daftar standar yang direkomendasikan dan produk yang sesuai yang dapat digunakan untuk mengimplementasikan blok bangunan

##  Mengapa menggunakan standar TOGAF sebagai framework untuk Enterprise Architecture?
_Why use the TOGAF standard as a framework for Enterprise Architecture?_

Standar TOGAF telah dikembangkan melalui upaya kolaboratif seluruh komunitas. Menggunakan hasil standar TOGAF dalam Enterprise Architecture yang konsisten, mencerminkan kebutuhan pemangku kepentingan, menggunakan praktik terbaik, dan memberikan pertimbangan baik untuk persyaratan saat ini maupun kebutuhan bisnis yang dirasakan di masa mendatang.

Mengembangkan dan mempertahankan Enterprise Architecture adalah proses yang kompleks secara teknis yang melibatkan banyak pemangku kepentingan dan proses pengambilan keputusan dalam organisasi. Standar TOGAF memainkan peran penting dalam menstandarkan dan mengurangi risiko proses pengembangan arsitektur. Standar TOGAF memberikan kerangka praktik terbaik untuk menambah nilai, dan memungkinkan organisasi membangun solusi yang dapat diterapkan dan ekonomis yang menangani masalah dan kebutuhan bisnis mereka.

##  Siapa yang akan mendapat manfaat dari penggunaan standar TOGAF?
_Who would benefit from using the TOGAF standard?_

Setiap organisasi yang melakukan, atau berencana untuk melakukan, pengembangan dan penerapan Arsitektur Perusahaan untuk mendukung transformasi bisnis akan mendapat manfaat dari penggunaan standar TOGAF.

Organisasi yang mencari Arus Informasi Tanpa Batas™ dapat menggunakan standar TOGAF untuk mendefinisikan dan mengimplementasikan struktur dan proses untuk memungkinkan akses ke informasi terintegrasi di dalam dan di antara perusahaan.
Organisasi yang merancang dan mengimplementasikan Arsitektur Perusahaan menggunakan standar TOGAF dijamin akan memiliki desain dan spesifikasi pengadaan yang dapat memfasilitasi penerapan sistem terbuka, sehingga memungkinkan manfaat sistem terbuka dengan risiko yang lebih rendah.
***

# BAB 2. Konsep
##  2.1 Apa itu Standar TOGAF?
_What is the TOGAF Standard?_

Standar TOGAF adalah kerangka kerja arsitektur. menyediakan metode dan alat untuk membantu dalam penerimaan, produksi, penggunaan, dan pemeliharaan Arsitektur Perusahaan, dan didasarkan pada model proses berulang yang didukung oleh praktik terbaik dan kumpulan aset arsitektur yang ada yang dapat digunakan kembali.

## 2.2 Apa itu Arsitektur dalam Konteks Standar TOGAF? 
_What is Architecture in the Context of the TOGAF Standard?_

**ISO/IEC/IEEE 42010:2011** mendefinisikan "arsitektur" sebagai:
"Konsep dasar atau sifat dari suatu sistem di lingkungannya diwujudkan dalam unsur-unsurnya, hubungan, dan prinsip-prinsip desain dan evolusi."

Standar TOGAF mencakup tetapi tidak secara ketat mematuhi terminologi **ISO/IEC/IEEE 42010:2011**. Selain definisi "arsitektur" ISO/IEC/IEEE 42010: 2011, standar TOGAF mendefinisikan arti kedua tergantung pada konteksnya:

"Struktur komponen, keterkaitannya, dan prinsip serta pedoman yang mengatur desain dan evolusinya dari waktu ke waktu."

Standar TOGAF menganggap perusahaan sebagai suatu sistem dan berupaya mencapai keseimbangan antara mempromosikan konsep dan terminologi yang diambil dari standar yang relevan, dan terminologi yang diterima secara umum yang akrab bagi mayoritas pembaca TOGAF. 

Untuk lebih lanjut tentang terminologi, lihat bagian 3 dan Bagian IV,Bab 31.

##  2.3 Jenis Arsitektur Apa yang Dihadapi Standar TOGAF?
_What Kind of Architecture Does the TOGAF Standard Deal With?_

Ada empat domain arsitektur yang secara umum diterima sebagai himpunan bagian dari keseluruhan Arsitektur Perusahaan, yang kesemuanya dirancang untuk didukung oleh standar TOGAF:

* **Arsitektur Bisnis** mendefinisikan strategi bisnis, tata kelola, organisasi, dan proses bisnis utama
* **Arsitektur Data** menggambarkan struktur aset data logis dan fisik organisasi dan sumber daya manajemen data
* **Arsitektur Aplikasi** menyediakan cetak biru (_blueprint_) untuk aplikasi individual yang akan digunakan, interaksinya, dan hubungannya dengan proses bisnis organisasi
* **Arsitektur Teknologi** menjelaskan kemampuan perangkat lunak dan perangkat keras logis yang diperlukan untuk mendukung penerapan layanan bisnis, data, dan aplikasi; termasuk infrastruktur TI, middleware, jaringan, komunikasi, pemrosesan, standar, dll.
 
##  2.4 Metode Pengembangan Arsitektur (_Architecture Development Method_)

Metode Pengembangan Arsitektur  TOGAF (ADM) menyediakan proses yang teruji dan dapat diulang untuk mengembangkan arsitektur. ADM termasuk membangun kerangka kerja arsitektur, mengembangkan konten arsitektur, transisi, dan mengatur realisasi arsitektur.

Semua aktivitas ini dilakukan dalam siklus iteratif dari definisi dan realisasi arsitektur berkelanjutan yang memungkinkan organisasi mengubah perusahaan mereka dengan cara yang terkendali sebagai respons terhadap tujuan dan peluang bisnis

###  Tahapan dalam ADM adalah sebagai berikut:
1. **Fase Pendahuluan** (_Preliminary Phase_) menjelaskan kegiatan persiapan dan inisiasi yang diperlukan untuk membuat Kemampuan Arsitektur termasuk penyesuaian kerangka kerja TOGAF dan definisi Prinsip Arsitektur
2. **Fase A: Visi Arsitektur** (_Architecture Vision_) menggambarkan fase awal dari siklus pengembangan arsitektur Ini mencakup informasi tentang menentukan ruang lingkup inisiatif pengembangan arsitektur, mengidentifikasi pemangku kepentingan, membuat Visi Arsitektur, dan mendapatkan persetujuan untuk melanjutkan pengembangan arsitektur.
3. **Fase B: Arsitektur Bisnis** (_Business Architecture_) menjelaskan tentang pengembangan Arsitektur Bisnis untuk mendukung Architecture Vision yang telah disepakati
4. **Fase C: Arsitektur Sistem Informasi** (_Information Systems Architectures_) menjelaskan tentang pengembangan Arsitektur Sistem Informasi untuk mendukung Architecture Vision yang telah disepakati
5. **Fase D: Arsitektur Teknologi** (_Technology Architecture_) menjelaskan perkembangan Arsitektur Teknologi untuk mendukung Architecture Vision yang telah disepakati
6. **Fase E: Peluang & Solusi** ( _Opportunities & Solutions_ ) melakukan perencanaan implementasi awal dan identifikasi kendaraan pengiriman untuk arsitektur yang ditentukan pada fase sebelumnya
7. **Fase F: Perencanaan Migrasi** ( _Migration Planning_ ) membahas cara berpindah dari Baseline ke Arsitektur Target dengan menyelesaikan Rencana Implementasi dan Migrasi yang terperinci
8. **Fase G: Tata Kelola Implementasi** (_Implementation Governance_) memberikan pengawasan arsitektur implementasi
9. **Fase H: Manajemen Perubahan Arsitektur** (_Architecture Change Management_) menetapkan prosedur untuk mengelola perubahan ke arsitektur baru
10. **Manajemen Persyaratan** (_Requirements Management_) memeriksa proses mengelola persyaratan arsitektur di seluruh ADM

## 2.5 Kiriman, Artefak, dan Blok Bangunan (_Deliverables, Artifacts, and Building Blocks_)
Arsitek yang melaksanakan Metode Pengembangan Arsitektur(ADM) akan menghasilkan sejumlah keluaran sebagai hasil dari upaya mereka, seperti alur proses, persyaratan arsitektur, rencana proyek, penilaian kepatuhan proyek, dll. Kerangka Konten Arsitektur TOGAF (lihat Bagian IV,Bab 29) menyediakan model struktural untuk konten arsitektural yang memungkinkan produk kerja utama didefinisikan, disusun, dan disajikan secara konsisten.

Kerangka Konten Arsitektur menggunakan tiga kategori berikut untuk menggambarkan jenis produk karya arsitektur dalam konteks penggunaan:

1. A **dapat dikirim (_deliverable_)**  adalah produk kerja yang ditentukan secara kontraktual dan pada gilirannya secara formal ditinjau, disetujui, dan ditandatangani oleh para pemangku kepentingan.

Kiriman mewakili keluaran proyek dan kiriman yang ada dalam bentuk dokumentasi biasanya akan diarsipkan pada penyelesaian proyek, atau dialihkan ke Repositori Arsitektur sebagai model referensi, standar, atau potret Lanskap Arsitektur pada suatu titik waktu.

2. Sebuah **artefak** merupakan produk karya arsitektur yang menggambarkan suatu aspek arsitektur.

Artefak umumnya diklasifikasikan sebagai katalog (daftar benda), matriks (menunjukkan hubungan antar benda), dan diagram (gambar benda). Contohnya termasuk katalog persyaratan, matriks interaksi bisnis, dan diagram kasus penggunaan. Pengiriman arsitektur dapat berisi banyak artefak dan artefak akan membentuk konten Repositori Arsitektur.

3. A **blok bangunan** (_building block_) mewakili komponen kemampuan perusahaan (berpotensi dapat digunakan kembali) yang dapat digabungkan dengan blok bangunan lain untuk menghadirkan arsitektur dan solusi.

Blok bangunan dapat didefinisikan pada berbagai tingkat detail, tergantung pada tahap perkembangan arsitektur apa yang telah dicapai. Misalnya, pada tahap awal, sebuah blok bangunan dapat terdiri dari nama atau deskripsi garis besar. Nantinya, sebuah blok bangunan dapat diuraikan menjadi beberapa blok bangunan pendukung dan dapat disertai dengan spesifikasi lengkap. Blok bangunan dapat berhubungan dengan "arsitektur" atau "solusi".

* — **Blok Bangunan Arsitektur **(_Architecture Building Blocks_) (ABB)biasanya menjelaskan kemampuan yang diperlukan dan membentuk spesifikasi _Solution Building Blocks_ (SBB); misalnya, kemampuan layanan pelanggan mungkin diperlukan dalam suatu perusahaan, didukung oleh banyak SBB, seperti proses, data, dan perangkat lunak aplikasi

* — **Blok Penyusun Solusi** (_Solution Building Blocks_) (SBB) mewakili komponen yang akan digunakan untuk mengimplementasikan kemampuan yang dibutuhkan; misalnya, jaringan adalah blok bangunan yang dapat dijelaskan melalui artefak pelengkap dan kemudian digunakan untuk merealisasikan solusi bagi perusahaan

Hubungan antara kiriman, artefak, dan blok bangunan ditunjukkan pada Gambar 2-1.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/e33c0e77-d68d-4498-a391-39017c8ad98f)

**Gambar 2-1 Hubungan antara Kiriman, Artefak, dan Blok Bangunan**

Misalnya, Dokumen Definisi Arsitektur adalah hasil yang mendokumentasikan Deskripsi Arsitektur. Dokumen ini akan berisi sejumlah artefak pelengkap yang merupakan pandangan dari blok bangunan yang relevan dengan arsitektur. Misalnya, diagram alir proses (artefak) dapat dibuat untuk menggambarkan proses penanganan panggilan target (blok bangunan). Artefak ini juga dapat menjelaskan blok bangunan lainnya, seperti aktor yang terlibat dalam proses (misalnya, Perwakilan Layanan Pelanggan). Contoh hubungan antara kiriman, artefak, dan blok bangunan diilustrasikan dalam Gambar 29-2.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/865ce603-eb94-4d63-84b4-385ff5dd4691)

**Gambar 2-2 Contoh — Dokumen Definisi Arsitektur**

***
## 2.6 Kesinambungan Perusahaan (Enterprise Continuum)

Standar TOGAF mencakup konsep Kesinambungan Perusahaan, yang menetapkan konteks yang lebih luas untuk seorang arsitek dan menjelaskan bagaimana solusi generik dapat dimanfaatkan dan dispesialisasikan untuk mendukung persyaratan organisasi individual. Kesinambungan Perusahaan (_Enterprise Continuum_) adalah tampilan Repositori Arsitektur yang menyediakan metode untuk mengklasifikasikan arsitektur dan artefak solusi saat mereka berevolusi dari Arsitektur Dasar generik menjadi Arsitektur Khusus Organisasi. Rangkaian Perusahaan terdiri dari dua konsep yang saling melengkapi: Rangkaian Arsitektur dan Rangkaian Solusi.

Tinjauan tentang struktur dan konteks untuk Kesinambungan Perusahaan ditampilkan di Gambar 2-3.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/0d5ef944-928c-43a1-8cf3-15c1c8ef7b43)

**Gambar 2-3 Kesinambungan Perusahaan** (Enterprise Continuum)
***

## 2.7 Repositori Arsitektur (Architecture Repository)

Mendukung Kesinambungan Perusahaan adalah konsep Repositori Arsitektur yang dapat digunakan untuk menyimpan berbagai kelas keluaran arsitektur pada berbagai tingkat abstraksi, yang dibuat oleh ADM. Dengan cara ini, standar TOGAF memfasilitasi pemahaman dan kerja sama antara pemangku kepentingan dan praktisi di berbagai tingkatan.

Melalui Kesinambungan Perusahaan dan Architecture Repository, arsitek didorong untuk memanfaatkan semua sumber daya dan aset arsitektur lain yang relevan dalam mengembangkan Arsitektur Khusus Organisasi.

Dalam konteks ini, TOGAF ADM dapat dianggap menggambarkan siklus hidup proses yang beroperasi di berbagai tingkatan dalam organisasi, beroperasi dalam kerangka kerja tata kelola holistik dan menghasilkan keluaran yang selaras yang berada dalam Repositori Arsitektur. Kesinambungan Perusahaan memberikan konteks yang berharga untuk memahami model arsitektur: ini menunjukkan blok bangunan dan hubungannya satu sama lain, serta kendala dan persyaratan pada siklus pengembangan arsitektur.

**Struktur Repositori Arsitektur TOGAF ditunjukkan pada Gambar 2-4.**

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/cd6995c0-58c6-4fd5-a81b-c7fe3cb06b09)

**Gambar 2-4 Struktur Repositori Arsitektur TOGAF**

Komponen utama dalam **Architecture Repository** adalah sebagai berikut:
* **Metamodel Arsitektur** (_Architecture Metamodel_) menjelaskan aplikasi kerangka kerja arsitektur yang disesuaikan secara organisasi, termasuk metamodel untuk konten arsitektur
* **Kemampuan Arsitektur** (_Architecture Capability_) mendefinisikan parameter, struktur, dan proses yang mendukung tata kelola Repositori Arsitektur
* **Lanskap Arsitektur** (_Architecture Landscape_) adalah representasi arsitektural dari aset yang digunakan dalam perusahaan yang beroperasi pada titik waktu tertentu — lanskap kemungkinan ada pada berbagai tingkat abstraksi untuk menyesuaikan dengan tujuan arsitektur yang berbeda
* **Basis Informasi Standar** ( _Standards Information Base_) (SIB) menangkap standar yang harus dipatuhi oleh arsitektur baru, yang dapat mencakup standar industri, produk dan layanan pilihan dari pemasok, atau layanan bersama yang sudah digunakan dalam organisasi
* **Perpustakaan Referensi** (_Reference Library_) menyediakan pedoman, template, pola, dan bentuk bahan referensi lainnya yang dapat dimanfaatkan untuk mempercepat pembuatan arsitektur baru untuk perusahaan
* **Catatan Tata Kelola** (_Governance Log_) memberikan catatan aktivitas tata kelola di seluruh perusahaan
* **Repositori Persyaratan Arsitektur** (_Architecture Requirements Repository_) memberikan pandangan tentang semua persyaratan arsitektur resmi yang telah disetujui oleh Dewan Arsitektur
* **Lanskap Solusi** (_Solutions Landscape_) menyajikan representasi arsitektur dari SBBs yang mendukung Lanskap Arsitektur yang telah direncanakan atau diterapkan oleh perusahaan

***
## 2.8 Membangun dan Memelihara Kapabilitas Arsitektur Perusahaan (_Establishing and Maintaining an Enterprise Architecture Capability_)

Untuk melaksanakan aktivitas arsitektur secara efektif dalam suatu perusahaan, perlu menempatkan kemampuan bisnis yang sesuai untuk arsitektur, melalui struktur organisasi, peran, tanggung jawab, keterampilan, dan proses. 

**Tinjauan Kemampuan Arsitektur TOGAF ditampilkan di Gambar 2-5**.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/48b1fcd9-ae8d-4ff5-bd8c-4e67b62930dc)

**Gambar 2-5 Tinjauan Kemampuan Arsitektur TOGAF ( _TOGAF Architecture Capability Overview_ )**

***
## 2.9 Membangun Kemampuan Arsitektur sebagai Entitas Operasional  (_Establishing the Architecture Capability as an Operational Entity_)

Kemampuan Bidang Yang di perlukan dalam praktek Arsitektur Perusahaan sebagai berikut:
* Manajemen keuangan (_Financial Management_)
* Manajemen kinerja (_Performance Management_)
* Manajemen Pelayanan (_Service Management_)
* Manajemen Risiko (_Risk Management_)(lihat Bagian A.54)
* Pengelolaan sumber daya (_Resource Management_)
* Komunikasi dan Manajemen Pemangku Kepentingan (_Communications and Stakeholder Management_) (lihat Bagian 3.33)
* Manajemen mutu (_Quality Management_)
* Manajemen Pemasok (_Supplier Management_) (lihat Bagian A.60)
* Manajemen Konfigurasi (_Configuration Management_) (lihat Bagian A.7)
* Manajemen Lingkungan (_Environment Management_)

Inti dari gagasan mengoperasikan arsitektur yang berkelanjutan adalah pelaksanaan tata kelola yang terdefinisi dengan baik dan efektif, di mana semua aktivitas arsitektural yang signifikan dikendalikan dan diselaraskan dalam satu kerangka kerja.

Karena tata kelola telah menjadi persyaratan yang semakin terlihat untuk manajemen organisasi, penyertaan tata kelola dalam standar TOGAF menyelaraskan kerangka kerja dengan praktik terbaik bisnis saat ini dan juga memastikan tingkat visibilitas, panduan, dan kontrol yang akan mendukung semua persyaratan dan kewajiban pemangku kepentingan arsitektur.

Manfaat Tata Kelola Arsitektur (_Architecture Governance_) antara lain:
* Peningkatan transparansi akuntabilitas, dan pendelegasian wewenang yang terinformasi
* Manajemen risiko yang terkendali
* Perlindungan basis aset yang ada melalui memaksimalkan penggunaan kembali komponen arsitektur yang ada
Kontrol proaktif, pemantauan, dan mekanisme manajemen
* Penggunaan ulang proses, konsep, dan komponen di semua unit bisnis organisasi
* Penciptaan nilai melalui pemantauan, pengukuran, evaluasi, dan umpan balik
* Peningkatan visibilitas yang mendukung proses internal dan persyaratan pihak eksternal; khususnya, peningkatan visibilitas pengambilan keputusan di tingkat yang lebih rendah memastikan pengawasan pada tingkat yang sesuai dalam perusahaan terhadap keputusan yang mungkin memiliki konsekuensi strategis yang luas bagi organisasi
* Nilai pemegang saham yang lebih besar; khususnya, Arsitektur Perusahaan semakin mewakili kekayaan intelektual inti perusahaan — penelitian telah menunjukkan korelasi antara peningkatan nilai pemegang saham dan perusahaan yang dikelola dengan baik
* Terintegrasi dengan proses dan metodologi yang ada dan melengkapi fungsionalitas dengan menambahkan kemampuan kontrol

Detail lebih lanjut tentang membangun Kemampuan Arsitektur Perusahaan diberikan di Bagian VI,Bab 39.

***
## 2.10 Menggunakan Standar TOGAF dengan Framework Lain (_Using the TOGAF Standard with Other Frameworks_)

Dua elemen kunci dari kerangka kerja Arsitektur Perusahaan adalah:
* Definisi penyampaian yang harus dihasilkan oleh aktivitas arsitek
* Penjelasan tentang metode yang harus dilakukan

Dengan beberapa pengecualian, sebagian besar kerangka kerja Enterprise Arsitektur berfokus pada yang pertama ini — kumpulan kiriman tertentu — dan relatif diam tentang metode yang akan digunakan untuk membuatnya (sengaja, dalam beberapa kasus).

Karena standar TOGAF adalah kerangka umum dan dimaksudkan untuk digunakan dalam berbagai macam lingkungan, ia menyediakan kerangka kerja konten yang fleksibel dan dapat diperluas yang mendukung serangkaian kiriman arsitektur generik.

Akibatnya, kerangka kerja TOGAF dapat digunakan dengan sendirinya, dengan generik kiriman yang dijelaskannya; atau kiriman ini dapat diganti atau diperpanjang dengan lebih set tertentu, didefinisikan dalam kerangka kerja lain yang dianggap relevan oleh arsitek.

Dalam semua kasus, diharapkan arsitek akan mengadaptasi dan membangun kerangka kerja TOGAF untuk menentukan metode yang disesuaikan yang diintegrasikan ke dalam proses dan struktur organisasi perusahaan. Penyesuaian arsitektur ini mungkin termasuk mengadopsi elemen dari kerangka kerja arsitektur lain, atau mengintegrasikan metode TOGAF dengan kerangka kerja standar lain atau praktik terbaik, seperti ITIL®, CMMI®, COBIT®, PANGERAN2®, PMBOK®, dan MSP®. Mungkin juga termasuk mengadopsi bahan referensi dari Perpustakaan TOGAF, seperti IT4IT™Arsitektur Referensi. Pedoman mengadaptasi TOGAF ADM sedemikian rupa diberikan pada Bagian II, Bagian 4.3.

Sebagai kerangka umum dan metode untuk Enterprise Arsitektur , standar TOGAF menyediakan kemampuan dan lingkungan kolaboratif untuk berintegrasi dengan kerangka kerja lain. Organisasi dapat sepenuhnya memanfaatkan domain bisnis vertikal, area teknologi horizontal (seperti keamanan atau pengelolaan), atau area aplikasi (seperti e-Commerce) untuk menghasilkan kerangka Enterprise Arsitektur yang kompetitif yang memaksimalkan peluang bisnis mereka

***

# BAB 3 Definisi (Definitions)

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

Lihat juga Bagian 3.39.

## 3.10 Metode Pengembangan Arsitektur (Architecture Development Method) (ADM)
Inti dari kerangka TOGAF. Pendekatan multi-fase, iteratif untuk mengembangkan dan menggunakan Arsitektur Perusahaan untuk membentuk dan mengatur proyek transformasi dan implementasi bisnis.

Catatan : ADM dijelaskan dalam Bagian II: Metode Pengembangan Arsitektur (ADM).

## 3.11 Domain Arsitektur (Architecture Domain)
Area arsitektur sedang dipertimbangkan. Framework TOGAF memiliki empat domain arsitektur utama: bisnis, data, aplikasi, dan teknologi. Domain lain juga dapat dipertimbangkan (mis., keamanan).

## 3.12 Kerangka Arsitektur (Architecture Framework)
Struktur konseptual yang digunakan untuk merencanakan, mengembangkan, mengimplementasikan, mengatur, dan mempertahankan arsitektur.

## 3.13 Tata Kelola Arsitektur (Architecture Governance)
Praktek memantau dan mengarahkan pekerjaan yang berhubungan dengan arsitektur. Tujuannya adalah untuk memberikan hasil yang diinginkan dan mematuhi prinsip, standar, dan peta jalan yang relevan.

Lihat juga Bagian 3.43

## 3.14 Arsitektur Lansekap (Architecture Landscape)
Representasi arsitektur aset yang digunakan, atau direncanakan, oleh perusahaan pada titik waktu tertentu.

3.15 Model Arsitektur (Architecture Model)
Representasi dari subjek yang diminati.

Catatan:Model arsitektur memberikan skala yang lebih kecil, disederhanakan, dan/atau representasi abstrak dari materi pelajaran.

Lihat juga Bagian 3.72,Bagian 3.17, Dan Bagian 3.18.

## 3.16 Prinsip Arsitektur (Architecture Principle)
Pernyataan niat kualitatif yang harus dipenuhi oleh arsitektur.

Catatan:Satu set sampel Prinsip Arsitektur didefinisikan dalam Bagian III, Bab 20.

## 3.17 Tampilan Arsitektur (Architecture View)
Representasi sistem dari perspektif serangkaian masalah terkait.

Catatan:Di beberapa bagian standar ini, istilah "tampilan" digunakan sebagai sinonim untuk "tampilan arsitektur".

Lihat juga Bagian 3.72 Dan Bagian 3.18.

## 3.18 Sudut Pandang Arsitektur (Architecture Viewpoint)
Spesifikasi konvensi untuk jenis tampilan arsitektur tertentu.

Catatan:Sudut pandang arsitektur juga dapat dilihat sebagai definisi atau skema untuk jenis tampilan arsitektur tersebut. Ini menetapkan konvensi untuk membangun, menafsirkan, dan menggunakan tampilan arsitektur untuk mengatasi masalah khusus (atau serangkaian masalah) tentang sistem kepentingan.
Di beberapa bagian standar ini, istilah "sudut pandang" digunakan sebagai sinonim untuk "sudut pandang arsitektur".

Lihat juga Bagian A.38.

## 3.19 Visi Arsitektur (Architecture Vision)
Deskripsi singkat tentang Arsitektur Target yang menjelaskan nilai bisnisnya dan perubahan pada perusahaan yang akan dihasilkan dari penerapannya yang berhasil. Ini berfungsi sebagai visi aspirasional dan batas untuk pengembangan arsitektur terperinci.

Catatan:Fase A (Visi Arsitektur) dijelaskan di Bagian II,Bab 6.

## 3.20 Artefak
Produk karya arsitektur yang menggambarkan suatu aspek arsitektur.

Lihat jugaBagian 3.23.

## 3.21 Garis Dasar (Baseline)
Sebuah spesifikasi yang telah ditinjau dan disepakati secara formal, yang selanjutnya berfungsi sebagai dasar untuk pengembangan atau perubahan lebih lanjut dan yang dapat diubah hanya melalui prosedur kontrol perubahan formal atau jenis prosedur seperti manajemen konfigurasi.

## 3.22 Arus Informasi Tanpa Batas™ (Boundaryless Information Flow)
Representasi singkat dari "akses ke informasi terintegrasi untuk mendukung perbaikan proses bisnis" yang mewakili keadaan yang diinginkan dari infrastruktur perusahaan yang spesifik untuk kebutuhan bisnis organisasi.

Catatan:Kebutuhan akan Aliran Informasi Tanpa Batas — merek dagang dari The Open Group — dijelaskan dalam TOGAF®Panduan Seri: Model Referensi Infrastruktur Informasi Terpadu TOGAF (III-RM).

## 3.23 Blok Bangunan (Building Block)
Komponen kapabilitas perusahaan (berpotensi dapat digunakan kembali) yang dapat digabungkan dengan blok bangunan lain untuk menghadirkan arsitektur dan solusi.

Catatan:Blok bangunan dapat didefinisikan pada berbagai tingkat detail, tergantung pada tahap perkembangan arsitektur apa yang telah dicapai. Misalnya, pada tahap awal, sebuah blok bangunan dapat terdiri dari nama atau deskripsi garis besar. Nantinya, sebuah blok bangunan dapat diuraikan menjadi beberapa blok bangunan pendukung dan dapat disertai dengan spesifikasi lengkap. Blok bangunan dapat berhubungan dengan "arsitektur" atau "solusi".
Blok bangunan dijelaskan dalam Bagian IV,Bab 33.

Lihat juga Bagian 3.20.

## 3.24 Arsitektur Bisnis (Business Architecture)
Representasi dari pandangan bisnis holistik dan multidimensi tentang: kapabilitas, pengiriman nilai ujung ke ujung, informasi, dan struktur organisasi; dan hubungan antara pandangan bisnis dan strategi, produk, kebijakan, inisiatif, dan pemangku kepentingan.

Catatan:Arsitektur Bisnis menghubungkan elemen bisnis dengan tujuan bisnis dan elemen domain lainnya.

Arsitektur Bisnis dijelaskan pada Bagian II,Bab 7.

## 3.25 Kemampuan Bisnis (Business Capability)
Kemampuan tertentu yang mungkin dimiliki atau ditukar oleh bisnis untuk mencapai tujuan tertentu.

## 3.26 Fungsi Bisnis (Business Function)
Memberikan kemampuan bisnis yang sangat selaras dengan organisasi, tetapi tidak harus secara eksplisit diatur oleh organisasi.

## 3.27 Tata Kelola Bisnis (Business Governance)
Berkaitan dengan memastikan bahwa proses dan kebijakan bisnis (dan operasinya) memberikan hasil bisnis dan mematuhi peraturan bisnis yang relevan.

## 3.28 Model Bisnis (Business Model)
Model yang menggambarkan alasan bagaimana suatu perusahaan menciptakan, memberikan, dan menangkap nilai.

## 3.29 Layanan Bisnis (Business Service)
Mendukung kapabilitas bisnis melalui antarmuka yang ditentukan secara eksplisit dan diatur secara eksplisit oleh organisasi.

## 3.30 Kemampuan (Capability)
Kemampuan yang dimiliki organisasi, orang, atau sistem.

Catatan:Misalnya, Arsitektur Perusahaan, pemasaran, kontak pelanggan, atau telemarketing keluar.

## 3.31 Arsitektur Kemampuan (Capability Architecture)
Deskripsi yang sangat rinci tentang pendekatan arsitektur untuk mewujudkan solusi atau aspek solusi tertentu.

## 3.32 Peningkatan Kemampuan  (Capability Increment)
Bagian diskrit dari arsitektur kapabilitas yang memberikan nilai spesifik. Ketika semua peningkatan telah selesai, kemampuan telah direalisasikan.

## 3.33 Komunikasi dan Manajemen Pemangku Kepentingan (Communications and Stakeholder Management)
Pengelolaan kebutuhan pemangku kepentingan praktik Arsitektur Perusahaan. Itu juga mengelola pelaksanaan komunikasi antara praktik dan pemangku kepentingan dan praktik dan konsumen layanannya.

Catatan:Manajemen pemangku kepentingan arsitektur dijelaskan dalam Bab 21.

## 3.34 Kekhawatiran (Concern)
Kepentingan dalam sistem yang relevan dengan satu atau lebih pemangku kepentingannya.

Catatan:Kekhawatiran mungkin berkaitan dengan aspek apa pun dari fungsi, pengembangan, atau operasi sistem, termasuk pertimbangan seperti kinerja, keandalan, keamanan, distribusi, dan kemampuan berevolusi dan dapat menentukan penerimaan sistem.

Lihat juga Bagian 3.72.

## 3.35 Tindakan (Course of Action)
Arah dan fokus yang diberikan oleh tujuan dan sasaran strategis, seringkali untuk menyampaikan proposisi nilai yang dicirikan dalam model bisnis.

## 3.36 Arsitektur Data (Data Architecture)
Deskripsi struktur dan interaksi jenis dan sumber data utama perusahaan, aset data logis, aset data fisik, dan sumber daya manajemen data.

Catatan:Arsitektur Data dijelaskan pada Bagian II,Bab 9.

## 3.37 Dapat Disampaikan (Deliverable)
Produk karya arsitektur yang ditentukan secara kontrak dan pada gilirannya secara formal ditinjau, disetujui, dan ditandatangani oleh para pemangku kepentingan.

Catatan:Kiriman mewakili keluaran proyek dan kiriman yang ada dalam bentuk dokumentasi biasanya akan diarsipkan pada penyelesaian proyek, atau dialihkan ke Repositori Arsitektur sebagai model referensi, standar, atau potret Lanskap Arsitektur pada suatu titik waktu.

## 3.38 Perusahaan (Enterprise)
Level tertinggi (biasanya) dari deskripsi organisasi dan biasanya mencakup semua misi dan fungsi. Suatu perusahaan akan sering menjangkau banyak organisasi.

## 3.39 Kesinambungan Perusahaan (Enterprise Continuum)
Mekanisme kategorisasi yang berguna untuk mengklasifikasikan arsitektur dan artefak solusi, baik internal maupun eksternal ke Repositori Arsitektur, karena mereka berkembang dari Arsitektur Dasar generik menjadi Arsitektur Khusus Organisasi.

Lihat jugaBagian 3.9 Dan Bagian 3.71.

## 3.40 Arsitektur Fondasi (Foundation Architecture)
Blok bangunan generik, hubungan antar mereka dengan blok bangunan lain, dikombinasikan dengan prinsip dan pedoman yang memberikan landasan di mana arsitektur yang lebih spesifik dapat dibangun.

## 3.41 Kerangka (Framework)
Struktur konten atau proses yang dapat digunakan sebagai alat untuk menyusun pemikiran, memastikan konsistensi dan kelengkapan.

## 3.42 Kesenjangan (Gap)
Pernyataan perbedaan antara dua negara. Digunakan dalam konteks analisis kesenjangan, di mana perbedaan antara Baseline dan Target Architecture diidentifikasi.

Catatan:Analisis kesenjangan dijelaskan pada Bagian III,Bab 23.

## 3.43 Tata Kelola (Governance)
Disiplin dalam memantau, mengelola, dan mengarahkan bisnis (atau lanskap SI/TI) untuk memberikan hasil bisnis yang diperlukan.

Lihat juga Bagian 3.13,Bagian 3.27, Dan Bagian A.40 di dalam Lampiran A.

## 3.44 Informasi (Information)
Setiap komunikasi atau representasi fakta, data, atau pendapat, dalam media atau bentuk apa pun, termasuk bentuk tekstual, numerik, grafik, kartografi, narasi, atau audio-visual.

## 3.45 Pelayanan Sistem Informasi (Information System Service)
ice)
1. Perilaku terpisah yang dapat diminta dari aplikasi (misalnya, masuk, memesan kursi kereta, mentransfer uang).

Catatan:Ini mendukung dan memungkinkan peran dan proses bisnis dengan menangkap atau menyediakan data atau mengotomatiskan proses. Itu bisa berbutir kasar atau berbutir halus (lih. kasus penggunaan atau cerita pengguna). Itu dapat ditemukan di dan dipanggil melalui antarmuka.
2. Elemen otomatis dari layanan bisnis.

## 3.46 Teknologi Informasi (Information Technology) (TI)
1. Manajemen siklus hidup informasi dan teknologi terkait yang digunakan oleh suatu organisasi.
2. Istilah umum yang mencakup semua atau beberapa bidang subjek yang berkaitan dengan industri komputer, seperti Kelangsungan Bisnis, Antarmuka TI Bisnis, Pemodelan dan Manajemen Proses Bisnis, Komunikasi, Kepatuhan dan Legislasi, Komputer, Manajemen Konten, Perangkat Keras, Manajemen Informasi , Internet, Lepas Pantai, Jaringan, Pemrograman dan Perangkat Lunak, Masalah Profesional, Manajemen Proyek, Keamanan, Standar, Penyimpanan, Komunikasi Suara dan Data. Berbagai negara dan industri menggunakan istilah payung lain untuk menggambarkan koleksi yang sama ini.
3. Suatu istilah yang biasanya diberikan kepada suatu departemen dalam suatu organisasi yang ditugaskan untuk menyediakan beberapa atau semua domain yang dijelaskan pada (2) di atas.
4. Nama alternatif yang biasa diadopsi termasuk Layanan Informasi, Manajemen Informasi, dkk

## 3.47 Interoperabilitas (Interoperability)
1. Kemampuan berbagi informasi dan layanan.
2. Kemampuan dua atau lebih sistem atau komponen untuk bertukar dan menggunakan informasi.
3. Kemampuan sistem untuk menyediakan dan menerima layanan dari sistem lain dan menggunakan layanan yang saling dipertukarkan untuk memungkinkan mereka beroperasi bersama secara efektif.

## 3.48 Logis (Logical)
Definisi implementasi-independen dari arsitektur, seringkali mengelompokkan entitas fisik terkait sesuai dengan tujuan dan strukturnya.

Catatan : Misalnya, produk dari beberapa vendor perangkat lunak infrastruktur semuanya dapat dikelompokkan secara logis sebagai Java®platform server aplikasi.

## 3.49 Metadata (Metadata) 
Data tentang data, dalam bentuk apa pun di media apa pun, yang menggambarkan karakteristik suatu entitas.

## 3.50 Metamodel (Metamodel)
Sebuah model yang menggambarkan bagaimana dan dengan apa arsitektur akan digambarkan secara terstruktur.

## 3.51 Metode (Method)
Pendekatan yang ditentukan dan dapat diulang untuk mengatasi jenis masalah tertentu.

## 3.52 Pemodelan (Modeling)
Teknik melalui konstruksi model yang memungkinkan subjek direpresentasikan dalam bentuk yang memungkinkan penalaran, wawasan, dan kejelasan tentang esensi materi pelajaran.

## 3.53 Jenis Model (Model Kind)
Konvensi untuk jenis pemodelan.

Catatan:Sudut pandang arsitektur mereferensikan satu atau lebih jenis model; tampilan arsitektur menggabungkan satu atau lebih model.

## 3.54 Tujuan (Objective)
Tonggak sejarah yang terikat waktu untuk sebuah organisasi yang digunakan untuk menunjukkan kemajuan menuju suatu tujuan; misalnya, "Tingkatkan utilisasi kapasitas sebesar 30% pada akhir tahun 2019 untuk mendukung rencana peningkatan pangsa pasar".

## 3.55 Peta Organisasi (Organization Map)
Artikulasi hubungan antara entitas utama yang membentuk perusahaan, mitranya, dan pemangku kepentingan.

## 3.56 Pola (Pattern)
Sebuah teknik untuk menempatkan blok bangunan ke dalam konteks; misalnya, untuk mendeskripsikan solusi yang dapat digunakan kembali untuk suatu masalah.

Catatan:Blok bangunan adalah apa yang Anda gunakan: (arsitektur) pola dapat memberi tahu Anda bagaimana Anda menggunakannya, kapan, mengapa, dan pertukaran apa yang harus Anda lakukan untuk melakukannya.
Lihat juga Bagian 3.23.

## 3.57 Fisik (Physical)
Deskripsi entitas dunia nyata. Elemen fisik dalam Arsitektur Perusahaan mungkin masih sangat abstrak dari Arsitektur Solusi, desain, atau tampilan implementasi.

## 3.58 Prinsip (Principle
Melihat Bagian 3.16.

## 3.59 Model Referensi (Reference Model) (RM)
Kerangka abstrak untuk memahami hubungan yang signifikan antara entitas [an] lingkungan, dan untuk pengembangan standar atau spesifikasi yang konsisten yang mendukung lingkungan tersebut.

Catatan : Model referensi didasarkan pada sejumlah kecil konsep pemersatu dan dapat digunakan sebagai dasar untuk pendidikan dan menjelaskan standar kepada non-spesialis. Model referensi tidak secara langsung terkait dengan standar, teknologi, atau detail implementasi konkret lainnya, tetapi ia berupaya menyediakan semantik umum yang dapat digunakan secara jelas di antara implementasi yang berbeda.

## 3.60 Repositori (Repository)
Sistem yang mengelola semua data perusahaan, termasuk data dan model proses serta informasi perusahaan lainnya.

Catatan : Data dalam repositori jauh lebih luas daripada kamus data, yang umumnya hanya mendefinisikan data yang menyusun database.

## 3.61 Persyaratan (Requirement)
Pernyataan kebutuhan yang harus dipenuhi oleh arsitektur atau paket kerja tertentu.

## 3.62 Peta Jalan (Roadmap)
Rencana abstrak untuk perubahan bisnis atau teknologi, biasanya beroperasi di berbagai disiplin ilmu selama beberapa tahun. Biasanya digunakan dalam frase Technology Roadmap, Architecture Roadmap, dll.

## 3.63 Peran ( Role )
1. Fungsi yang biasa atau yang diharapkan dari seorang aktor, atau peran seseorang atau sesuatu dalam tindakan atau peristiwa tertentu. Seorang aktor mungkin memiliki sejumlah peran.
2. Bagian yang dimainkan individu dalam organisasi dan kontribusi yang mereka berikan melalui penerapan keterampilan, pengetahuan, pengalaman, dan kemampuan mereka.

Lihat juga Bagian 3.2.

## 3.64 Arsitektur Segmen ( Segment Architecture )
Penjelasan rinci dan formal tentang area dalam suatu perusahaan, yang digunakan pada tingkat program atau portofolio untuk mengatur dan menyelaraskan aktivitas perubahan.

Lihat juga Bagian 3.74.

## 3.65 Layanan ( Service )
1. Kegiatan yang berulang; perilaku diskrit yang mungkin diminta atau dipicu oleh blok penyusun.

Catatan:Contohnya termasuk memeriksa kredit pelanggan, memberikan data cuaca, dan menggabungkan laporan pengeboran. Ini melayani klien atau pelanggan dengan memberikan output atau mengubah status sistem. Ini dapat didefinisikan dalam kontrak layanan logis yang mendefinisikan aliran input dan output dan/atau perubahan status. Itu merangkum setiap blok bangunan yang memproses aliran input dan output. Ini mungkin salah satu dari beberapa layanan dalam portofolio layanan atau Perjanjian Tingkat Layanan (SLA). Ini dapat dipanggil melalui antarmuka. Itu bisa berbutir kasar (membangun rumah) atau berbutir halus (mengambil alamat).

2. Unsur perilaku yang menyediakan fungsionalitas khusus sebagai tanggapan atas permintaan dari aktor atau layanan lainnya.

## 3.66 Orientasi Layanan ( Service Orientation )
Melihat perusahaan, sistem, atau blok bangunan dalam hal layanan yang disediakan dan dikonsumsi. 

Lihat juga Bagian 3.67.

## 3.67 Arsitektur Berorientasi Layanan ( Service-Oriented Architecture ) (SOA)
Gaya arsitektur yang mendukung orientasi layanan.
Lihat juga Bagian 3.6 Dan Bagian 3.66.

## 3.68 Portofolio Layanan ( Service Portfolio )
Kumpulan layanan, berpotensi definisi antarmuka.

Catatan : Ini digunakan dalam kerangka TOGAF untuk menentukan persyaratan untuk blok bangunan atau sistem.

## 3.69 Arsitektur Solusi (Solution Architecture )
Deskripsi tentang operasi atau aktivitas bisnis yang terpisah dan terfokus dan bagaimana SI/TI mendukung operasi tersebut.

Catatan : Arsitektur Solusi biasanya berlaku untuk proyek tunggal atau rilis proyek, membantu menerjemahkan persyaratan menjadi visi solusi, spesifikasi bisnis tingkat tinggi dan/atau sistem TI, dan portofolio tugas implementasi.

3.70 Blok Bangunan Solusi ( Solution Building Block ) (SBB)
Kandidat solusi yang sesuai dengan spesifikasi dari Architecture Building Block (ABB).

## 3.71 Rangkaian Solusi ( Solutions Continuum )
Bagian dari Kesinambungan Perusahaan. Repositori solusi yang dapat digunakan kembali untuk upaya implementasi di masa mendatang. Ini berisi implementasi dari definisi yang sesuai di Architecture Continuum.

Lihat juga Bagian 3.39 Dan Bagian 3.9.

## 3.72 Pemangku Kepentingan ( Stakeholder )
Seorang individu, tim, organisasi, atau kelasnya, yang memiliki kepentingan dalam suatu sistem.

## 3.73 Basis Informasi Standar ( Standards Information Base ) (SIB)
Basis data standar yang dapat digunakan untuk menentukan layanan tertentu dan komponen lain dari Arsitektur Khusus Organisasi.

Catatan:Basis Informasi Standar dijelaskan di Bagian V,Bagian 37.4.

## 3.74 Arsitektur Strategis (Strategic Architecture )
Ringkasan deskripsi formal perusahaan, menyediakan kerangka kerja pengorganisasian untuk aktivitas operasional dan perubahan, dan pandangan jangka panjang tingkat eksekutif untuk penetapan arah.

## 3.75 Arsitektur Sasaran ( Target Architecture )
Deskripsi keadaan arsitektur masa depan yang sedang dikembangkan untuk suatu organisasi.

Catatan:Mungkin ada beberapa status masa depan yang dikembangkan sebagai peta jalan untuk menunjukkan evolusi arsitektur ke status target.

## 3.76 Taksonomi Tampilan Arsitektur ( Taxonomy of Architecture Views )
Koleksi terorganisir dari semua tampilan arsitektur yang berkaitan dengan arsitektur.

## 3.77 Arsitektur Teknologi ( Technologi Architecture )
Deskripsi struktur dan interaksi layanan teknologi dan komponen teknologi.

Catatan:Arsitektur Teknologi dijelaskan di Bagian II,Bab 11.

## 3.78 Komponen Teknologi ( Technologi Component )
1. Sebuah blok bangunan teknologi. Sebuah teknologi infrastruktur generik yang mendukung dan mengaktifkan komponen aplikasi atau data (langsung atau tidak langsung) dengan menyediakan layanan teknologi.
2. Enkapsulasi infrastruktur teknologi yang mewakili kelas produk teknologi atau produk teknologi tertentu.

## 3.79 Layanan Teknologi ( Technpogy Service )
Kemampuan teknis yang diperlukan untuk menyediakan infrastruktur pendukung yang mendukung pengiriman aplikasi.

## 3.80 Arsitektur Transisi ( Transition Architecture )
Deskripsi formal dari satu keadaan arsitektur pada titik waktu yang signifikan secara arsitektural.

Catatan:Satu atau lebih Arsitektur Transisi dapat digunakan untuk menjelaskan perkembangan waktu dari Baseline ke Target Architecture.

Arsitektur Transisi dijelaskan di Bagian IV,Bagian 32.2.3.

## 3.81 Aliran Nilai ( Value Stream )
Representasi kumpulan aktivitas penambahan nilai ujung ke ujung yang menciptakan hasil keseluruhan untuk pelanggan, pemangku kepentingan, atau pengguna akhir.

3.82 Lihat ( View )
Melihat Bagian 3.17.

3.83 Sudut Pandang ( Viewpoint )
Melihat Bagian 3.18.

3.84 Pustaka Sudut Pandang ( Viewpoint Library )
Kumpulan spesifikasi sudut pandang arsitektur yang terdapat di bagian Perpustakaan Referensi dari Repositori Arsitektur.

3.85 Paket Kerja ( Work Package )
Serangkaian tindakan yang diidentifikasi untuk mencapai satu atau lebih tujuan untuk bisnis. Paket pekerjaan dapat menjadi bagian dari proyek, proyek lengkap, atau program.

***
# Bagian 2
# BAB 4 Pengantar Bagian II

Bab ini menjelaskan siklus Metode Pengembangan Arsitektur (ADM), mengadaptasi ADM, ruang lingkup arsitektur, dan integrasi arsitektur.

## 4.1 Ikhtisar ADM (_ADM Overview_)
TOGAF ADM merupakan hasil kontribusi berkelanjutan dari sejumlah besar praktisi arsitektur. Menjelaskan metode untuk mengembangkan dan mengelola siklus hidup Enterprise Architecture, dan membentuk inti dari standar TOGAF. dengan mengintegrasikan elemen standar TOGAF yang dijelaskan dalam dokumen ini serta aset arsitektur lain yang tersedia, untuk memenuhi kebutuhan bisnis dan TI organisasi.

### 4.1.1 ADM, Enterprise Continuum, dan Architecture Repository (_The ADM, Enterprise Continuum, and Architecture Repository_)
Enterprise Continuum menyediakan kerangka kerja dan konteks untuk mendukung pemanfaatan aset arsitektur yang relevan dalam menjalankan ADM. Aset ini dapat mencakup Deskripsi Arsitektur, model, dan pola yang diambil dari berbagai sumber, seperti yang dijelaskan di Bagian V: Rangkaian & Alat Perusahaan.

Enterprise Continuum mengkategorikan materi sumber arsitektur — baik konten repositori perusahaan organisasi itu sendiri maupun kumpulan model dan standar referensi yang relevan dan tersedia di industri.

Implementasi praktis dari Enterprise Continuum biasanya akan berbentuk Repositori Arsitektur (lihat Bagian V,Bab 37) yang mencakup referensi arsitektur, model, dan pola yang telah diterima untuk digunakan di dalam perusahaan, dan pekerjaan arsitektur sebenarnya yang dilakukan sebelumnya di dalam perusahaan. Arsitek akan berusaha untuk menggunakan kembali sebanyak mungkin dari Repositori Arsitektur yang relevan dengan proyek yang sedang dikerjakan. (Selain kumpulan materi sumber arsitektur, repositori juga akan berisi pekerjaan pengembangan arsitektur yang sedang berjalan.)

Di tempat-tempat yang relevan di seluruh ADM ada pengingat untuk mempertimbangkan aset arsitektur mana, jika ada, dari Repositori Arsitektur yang harus digunakan oleh arsitek. Dalam beberapa kasus — misalnya, dalam pengembangan Arsitektur Teknologi — ini mungkin Arsitektur Yayasan TOGAF. Dalam kasus lain — misalnya, dalam pengembangan Arsitektur Bisnis — ini mungkin menjadi model referensi untuk e-Commerce yang diambil dari industri pada umumnya.

Kriteria untuk menyertakan bahan sumber dalam Repositori Arsitektur organisasi biasanya akan menjadi bagian dari proses Tata Kelola Arsitektur Perusahaan. Proses tata kelola ini harus mempertimbangkan sumber daya yang tersedia baik di dalam maupun di luar perusahaan untuk menentukan kapan sumber daya umum dapat diadaptasi untuk kebutuhan perusahaan tertentu dan juga untuk menentukan di mana solusi spesifik dapat digeneralisasikan untuk mendukung penggunaan ulang yang lebih luas.

Pengembangan arsitektur adalah proses siklus yang berkelanjutan, dan dalam menjalankan ADM berulang kali dari waktu ke waktu, arsitek secara bertahap menambahkan lebih banyak konten ke Repositori Arsitektur organisasi. Meskipun fokus utama ADM adalah pada pengembangan arsitektur khusus perusahaan, dalam konteks yang lebih luas ini ADM juga dapat dilihat sebagai proses mengisi Repositori Arsitektur milik perusahaan dengan blok bangunan relevan yang dapat digunakan kembali yang diambil dari "kiri ", sisi yang lebih umum dari Enterprise Continuum.

Nyatanya, eksekusi pertama ADM seringkali menjadi yang tersulit, karena aset arsitektur yang tersedia untuk digunakan kembali akan relatif langka. Bahkan pada tahap pengembangan ini, akan ada aset arsitektur yang tersedia dari sumber eksternal seperti standar TOGAF, serta industri TI pada umumnya, yang dapat dimanfaatkan untuk mendukung upaya tersebut.

Eksekusi selanjutnya akan lebih mudah, karena semakin banyak aset arsitektur yang teridentifikasi, digunakan untuk mengisi Repositori Arsitektur organisasi, dan dengan demikian tersedia untuk digunakan kembali di masa mendatang.

### 4.1.2 ADM dan Arsitektur Fondasi

ADM juga berguna untuk mengisi Foundation Architecture dari suatu perusahaan. Persyaratan bisnis suatu perusahaan dapat digunakan untuk mengidentifikasi definisi dan pilihan yang diperlukan dalam Arsitektur Fondasi. Ini bisa berupa serangkaian model umum, definisi kebijakan dan tata kelola yang dapat digunakan kembali, atau bahkan sespesifik pemilihan teknologi utama (misalnya, jika diamanatkan oleh undang-undang). Populasi Foundation Architecture mengikuti prinsip yang sama dengan Enterprise Architecture, dengan perbedaan bahwa persyaratan untuk keseluruhan enterprise dibatasi untuk kepentingan keseluruhan dan dengan demikian kurang lengkap dibandingkan untuk enterprise tertentu.

Penting untuk diketahui bahwa model yang ada dari berbagai sumber ini, ketika diintegrasikan, belum tentu menghasilkan Arsitektur Perusahaan yang koheren. "Integratabilitas" Deskripsi Arsitektur dipertimbangkan dalamBagian 4.6.

### 4.1.3 ADM dan Pedoman dan Teknik Pendukung
Penerapan TOGAF ADM didukung oleh serangkaian sumber yang diperluas — pedoman, templat, daftar periksa, dan materi terperinci lainnya. Ini termasuk dalam:
1. Bagian III: Pedoman & Teknik ADM
2. Buku Putih dan Panduan diterbitkan oleh The Open Group, diklasifikasikan dan dirujuk di Perpustakaan TOGAF (lihathttps://publications.opengroup.org/togaf-library)

Pedoman dan teknik individu dijelaskan secara terpisah, sehingga dapat dirujuk dari poin-poin yang relevan dalam ADM sebagaimana diperlukan, daripada membuat teks terperinci mengacaukan deskripsi ADM itu sendiri.

## 4.2 Siklus Pengembangan Arsitektur
### 4.2.1 Poin Utama

Berikut ini adalah poin-poin penting tentang ADM:

* ADM bersifat iteratif, atas seluruh proses, antara fase, dan dalam fase (lihat Bagian III,Bab 18) Untuk setiap iterasi ADM, keputusan baru harus diambil untuk:
1. Luas cakupan perusahaan yang akan didefinisikan
2. Tingkat detail yang akan ditentukan
3. Luasnya jangka waktu yang dituju, termasuk jumlah dan luasnya jangka waktu antara
4. Aset arsitektur yang akan dimanfaatkan, termasuk:
5. Aset yang dibuat dalam iterasi sebelumnya dari siklus ADM dalam perusahaan
6. Aset tersedia di tempat lain dalam industri (kerangka kerja lain, model sistem, model industri vertikal, dll.)

* Keputusan-keputusan ini harus didasarkan pada penilaian praktis ketersediaan sumber daya dan kompetensi, dan nilai yang secara realistis dapat diharapkan untuk diperoleh perusahaan dari lingkup pekerjaan arsitektur yang dipilih.

* Sebagai metode generik, ADM dimaksudkan untuk digunakan oleh perusahaan di berbagai geografi yang berbeda dan diterapkan di sektor vertikal/jenis industri yang berbeda.

Dengan demikian, mungkin, tetapi tidak harus, disesuaikan dengan kebutuhan khusus. Misalnya, ini dapat digunakan bersama dengan serangkaian hasil kerja dari kerangka kerja lain, jika hal ini dianggap lebih sesuai untuk organisasi tertentu. (Misalnya, banyak lembaga Federal AS telah mengembangkan kerangka kerja individu yang menentukan kiriman khusus untuk kebutuhan departemen khusus mereka.)
Masalah-masalah ini dipertimbangkan secara rinci diBagian 4.3.


### 4.2.2 Struktur Dasar
Struktur dasar ADM ditunjukkan pada Gambar 4-1.
Sepanjang siklus ADM, perlu sering ada validasi hasil terhadap ekspektasi awal, baik untuk keseluruhan siklus ADM, maupun untuk fase proses tertentu.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/4f2f0d99-2ad6-425a-aa5f-4f928e54bde7)

Fase siklus ADM selanjutnya dibagi menjadi beberapa langkah; misalnya, langkah-langkah dalam fase pengembangan arsitektur (B, C, D) adalah sebagai berikut:
* Pilih model referensi, sudut pandang, dan alat
* Mengembangkan Deskripsi Arsitektur Baseline
* Kembangkan Deskripsi Arsitektur Target
* Lakukan analisis kesenjangan
* Tentukan kandidat komponen roadmap
* Atasi dampak di seluruh Lansekap Arsitektur
* Melakukan tinjauan pemangku kepentingan formal
* Finalisasi Arsitektur
* Buat Dokumen Definisi Arsitektur

Fase Manajemen Persyaratan adalah fase berkelanjutan yang memastikan bahwa setiap perubahan persyaratan ditangani melalui proses tata kelola yang sesuai dan tercermin dalam semua fase lainnya.

Suatu perusahaan dapat memilih untuk mencatat semua persyaratan baru, termasuk persyaratan yang berada dalam lingkup Pernyataan Pekerjaan Arsitektur saat ini melalui Repositori Persyaratan tunggal.

_Fase-fase siklus dijelaskan secara rinci dalam bab-bab berikut dalam Bagian II_.

Perhatikan bahwa keluaran dihasilkan sepanjang proses, dan bahwa keluaran pada fase awal dapat dimodifikasi pada fase selanjutnya. Pembuatan versi output dikelola melalui nomor versi. Dalam semua kasus, skema penomoran ADM diberikan sebagai contoh. Itu harus diadaptasi oleh arsitek untuk memenuhi persyaratan organisasi dan untuk bekerja dengan alat arsitektur dan repositori yang digunakan oleh organisasi.

Secara khusus, konvensi penomoran keengganan digunakan dalam ADM untuk mengilustrasikan evolusi Definisi Arsitektur Baseline dan Target.Tabel 4-1menjelaskan bagaimana konvensi ini digunakan.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/bd129480-a14b-4c76-8df8-1cfe036833dc)

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/5110be24-70e2-4f9a-8eed-dc1b337782e8)

## 4.3 Menyesuaikan ADM
ADM adalah metode generik untuk pengembangan arsitektur, yang dirancang untuk menangani sebagian besar persyaratan sistem dan organisasi. Namun, seringkali diperlukan untuk memodifikasi atau memperluas ADM agar sesuai dengan kebutuhan khusus. Salah satu tugas sebelum menerapkan ADM adalah meninjau komponen-komponennya agar dapat diterapkan, dan kemudian menyesuaikannya sesuai dengan keadaan masing-masing perusahaan. Kegiatan ini mungkin menghasilkan ADM "spesifik perusahaan".

Salah satu alasan ingin mengadaptasi ADM, yang penting untuk ditekankan, adalah urutan fase dalam ADM sampai batas tertentu bergantung pada kematangan disiplin arsitektur dalam perusahaan. Misalnya, jika kasus bisnis untuk melakukan arsitektur sama sekali tidak dikenali dengan baik, maka membuat Visi Arsitektur hampir selalu penting; dan Arsitektur Bisnis yang mendetail sering kali diperlukan untuk mendukung Visi Arsitektur, merinci kasus bisnis untuk pekerjaan arsitektur yang tersisa, dan mengamankan partisipasi aktif pemangku kepentingan utama dalam pekerjaan tersebut. Dalam kasus lain urutan yang sedikit berbeda mungkin lebih disukai; misalnya, inventarisasi terperinci dari lingkungan dasar dapat dilakukan sebelum menjalankan Arsitektur Bisnis.

Urutan fase juga dapat ditentukan oleh Prinsip Arsitektur dan prinsip bisnis suatu perusahaan. Sebagai contoh, prinsip-prinsip bisnis mungkin mendikte bahwa perusahaan bersiap untuk menyesuaikan proses bisnisnya untuk memenuhi kebutuhan solusi terpaket, sehingga dapat diimplementasikan dengan cepat untuk memungkinkan respons yang cepat terhadap perubahan pasar. Dalam kasus seperti itu, Arsitektur Bisnis (atau setidaknya penyelesaiannya) mungkin mengikuti penyelesaian Arsitektur Sistem Informasi atau Arsitektur Teknologi.

Alasan lain untuk mengadaptasi ADM adalah jika kerangka kerja TOGAF akan diintegrasikan dengan kerangka kerja perusahaan lain (seperti yang dijelaskan pada Bagian I,Bagian 2.10). Misalnya, suatu perusahaan mungkin ingin menggunakan kerangka kerja TOGAF dan ADM generiknya bersama dengan Kerangka Kerja Zachman, atau kerangka kerja Arsitektur Perusahaan lain yang memiliki serangkaian hasil kerja yang spesifik untuk sektor vertikal tertentu: Pemerintah, Pertahanan, e-Bisnis, Telekomunikasi, dll. ADM telah dirancang khusus dengan potensi integrasi ini.

Alasan lain yang memungkinkan untuk mengadaptasi ADM meliputi:
* ■ ADM adalah salah satu dari banyak proses perusahaan yang membentuk model tata kelola perusahaan

Ini melengkapi, dan mendukung, proses manajemen program standar lainnya, seperti untuk otorisasi, manajemen risiko, perencanaan dan penganggaran bisnis, perencanaan pengembangan, pengembangan sistem, dan pengadaan.

* ■ ADM diamanatkan untuk digunakan oleh kontraktor utama atau utama dalam situasi outsourcing, dan perlu disesuaikan untuk mencapai kompromi yang sesuai antara praktik kontraktor yang ada dan kebutuhan perusahaan kontraktor

* ■ Perusahaan adalah perusahaan kecil-menengah, dan ingin menggunakan metode "cut-down" yang lebih selaras dengan pengurangan tingkat sumber daya dan kompleksitas sistem yang khas dari lingkungan seperti itu.

* ■ Perusahaan sangat besar dan kompleks, terdiri dari banyak "perusahaan" yang terpisah tetapi saling terkait dalam kerangka kerja bisnis kolaboratif secara keseluruhan, dan metode arsitektur perlu diadaptasi untuk mengenali hal ini.

 Pendekatan yang berbeda untuk perencanaan dan integrasi dapat digunakan dalam kasus tersebut, termasuk yang berikut (mungkin dalam kombinasi):
 1. Perencanaan dan pengembangan dari atas ke bawah — merancang seluruh perusahaan meta yang saling berhubungan sebagai satu kesatuan (latihan yang 
 biasanya memperluas batas kepraktisan)
 2. Pengembangan arsitektur "generik" atau "referensi", tipikal perusahaan dalam organisasi, tetapi tidak mewakili perusahaan tertentu, yang kemudian 
 diharapkan dapat diadaptasi oleh masing-masing perusahaan untuk menghasilkan "contoh" arsitektur yang sesuai dengan perusahaan tertentu khawatir
 3. Replikasi — mengembangkan arsitektur spesifik untuk satu perusahaan, mengimplementasikannya sebagai pembuktian konsep, dan kemudian menganggapnya 
 sebagai "arsitektur referensi" untuk digandakan di perusahaan lain

* ■ Dalam vendor atau lingkungan produksi, arsitektur generik untuk keluarga produk terkait sering disebut sebagai "Arsitektur Lini Produk", dan proses analog dengan yang diuraikan di atas disebut "Rekayasa Lini Produk (berbasis Arsitektur)". ADM ditargetkan terutama pada arsitek di perusahaan pengguna TI, tetapi organisasi vendor yang produknya berbasis TI mungkin ingin mengadaptasinya sebagai metode umum untuk pengembangan Arsitektur Lini Produk.


## 4.4 Tata Kelola Arsitektur
ADM, apakah diadaptasi oleh organisasi atau digunakan seperti yang didokumentasikan di sini, adalah proses kunci untuk dikelola dengan cara yang sama seperti artefak arsitektur lainnya yang diklasifikasikan melalui Enterprise Continuum dan disimpan di Architecture Repository. Dewan Arsitektur harus puas bahwa metode ini diterapkan dengan benar di semua fase iterasi pengembangan arsitektur. Kepatuhan terhadap ADM merupakan dasar tata kelola arsitektur, untuk memastikan bahwa semua pertimbangan dibuat dan semua hasil yang diperlukan dihasilkan.

Pengelolaan semua artefak arsitektur, tata kelola, dan proses terkait harus didukung oleh lingkungan yang terkendali. Biasanya, ini akan didasarkan pada satu atau lebih repositori yang mendukung objek berversi, kontrol proses, dan status.

Area informasi utama yang dikelola oleh repositori tata kelola harus berisi jenis informasi berikut:
* ■ **Data referensi** (jaminan dari repositori milik organisasi/Enterprise Continuum, termasuk data eksternal; misalnya, COBIT, Arsitektur Referensi 
    IT4IT): digunakan untuk panduan dan instruksi selama implementasi proyek

    Ini termasuk rincian informasi yang diuraikan di atas. Data acuan tersebut mencakup uraian tentang prosedur tata kelola itu sendiri.
* ■ **Status Proses** : semua informasi mengenai keadaan proses tata kelola akan dikelola
     Contohnya termasuk permintaan kepatuhan yang luar biasa, permintaan dispensasi, dan investigasi penilaian kepatuhan.
* ■ **Informasi Pemeriksaan** : ini akan mencatat semua tindakan proses tata kelola yang telah selesai dan akan digunakan untuk mendukung:
1. — Keputusan kunci dan personel yang bertanggung jawab untuk setiap proyek arsitektur yang telah disetujui oleh proses tata kelola
2. — Referensi untuk pengembangan, panduan, dan prioritas proses arsitektural dan pendukung di masa mendatang

Artefak tata kelola dan proses itu sendiri merupakan bagian dari isi Repositori Arsitektur.


## 4.5 Lingkup Arsitektur
Ada banyak alasan untuk membatasi (atau membatasi) ruang lingkup kegiatan arsitektur yang akan dilakukan, sebagian besar terkait dengan batasan dalam:
* ■Otoritas organisasi tim yang memproduksi arsitektur
* ■Tujuan dan keprihatinan pemangku kepentingan untuk ditangani dalam arsitektur
* ■Ketersediaan orang, keuangan, dan sumber daya lainnya

Lingkup yang dipilih untuk aktivitas arsitektur idealnya memungkinkan pekerjaan semua arsitek dalam perusahaan diatur dan diintegrasikan secara efektif. Ini memerlukan satu set "partisi arsitektur" yang selaras yang memastikan arsitek tidak mengerjakan aktivitas duplikat atau konflik. Ini juga membutuhkan definisi penggunaan kembali dan hubungan kepatuhan antara partisi arsitektur.

Pembagian perusahaan dan aktivitas terkait arsitekturnya dibahas lebih detail di Bab 36.

Empat dimensi biasanya digunakan untuk mendefinisikan dan membatasi ruang lingkup arsitektur:
1. Luasnya: apa jangkauan penuh perusahaan, dan bagian apa dari jangkauan itu yang akan ditangani oleh upaya arsitek ini?
* — Banyak perusahaan berukuran sangat besar, secara efektif terdiri dari federasi unit-unit organisasi yang secara sah dapat dianggap sebagai perusahaan dengan hak mereka sendiri
* — Perusahaan modern semakin melampaui batas tradisionalnya, untuk merangkul kombinasi kabur dari perusahaan bisnis tradisional yang digabungkan dengan pemasok, pelanggan, dan mitra
2. Kedalaman: sampai tingkat detail apa upaya arsitek harus dilakukan?
Berapa banyak arsitektur yang "cukup"? Apa demarkasi yang tepat antara upaya arsitektur dan aktivitas terkait lainnya (desain sistem, rekayasa sistem, pengembangan sistem)?
3. Jangka waktu: periode waktu apa yang perlu diartikulasikan untuk Visi Arsitektur, dan apakah masuk akal (dalam hal kepraktisan dan sumber daya) untuk periode yang sama untuk dicakup dalam Deskripsi Arsitektur terperinci?
Jika tidak, berapa banyak Arsitektur Transisi yang akan ditentukan, dan berapa periode waktunya?
4. Domain ArsitekturDeskripsi Enterprise Architecture yang lengkap harus berisi keempat domain arsitektur (bisnis, data, aplikasi, teknologi), tetapi realitas kendala sumber daya dan waktu sering kali berarti tidak ada cukup waktu, dana, atau sumber daya untuk membangun top-down, all- Arsitektur inklusif Deskripsi mencakup keempat domain arsitektur, bahkan jika ruang lingkup perusahaan dipilih kurang dari keseluruhan perusahaan secara keseluruhan

Biasanya, ruang lingkup arsitektur pertama kali dinyatakan dalam hal keluasan, kedalaman, dan waktu. Setelah dimensi ini dipahami, kombinasi domain arsitektur yang sesuai dapat dipilih yang sesuai dengan masalah yang sedang ditangani. Teknik untuk menggunakan ADM untuk mengembangkan sejumlah arsitektur terkait dibahas dalam Bab 19.

Empat dimensi ruang lingkup arsitektur dieksplorasi secara rinci di bawah ini. Dalam setiap kasus, khususnya di lingkungan berskala besar di mana arsitektur harus dikembangkan secara federasi, ada bahaya arsitek mengoptimalkan dalam ruang lingkup aktivitas mereka sendiri, bukan di tingkat perusahaan secara keseluruhan. Seringkali sub-optimalisasi diperlukan di area tertentu, untuk mengoptimalkan di tingkat perusahaan. Tujuannya harus selalu untuk mencari kesamaan tingkat tertinggi dan fokus pada modul yang dapat diskalakan dan dapat digunakan kembali untuk memaksimalkan penggunaan kembali di tingkat perusahaan.


### 4.5.1 Luas (Breadth)
Salah satu keputusan kunci adalah fokus dari upaya arsitektur, dalam hal luasnya keseluruhan aktivitas perusahaan yang akan dicakup (sektor bisnis tertentu, fungsi, organisasi, wilayah geografis, dll.).

Seringkali diperlukan untuk memiliki sejumlah arsitektur berbeda yang ada di seluruh perusahaan, yang berfokus pada kerangka waktu, fungsi bisnis, atau persyaratan bisnis tertentu.

Untuk perusahaan besar yang kompleks, arsitektur federasi — arsitektur yang dikembangkan, dipelihara, dan dikelola secara independen yang selanjutnya diintegrasikan dalam kerangka kerja integrasi — adalah tipikal. Kerangka seperti itu menetapkan prinsip-prinsip untuk interoperabilitas, migrasi, dan kesesuaian. Hal ini memungkinkan unit bisnis tertentu memiliki arsitektur yang dikembangkan dan diatur sebagai proyek arsitektur yang berdiri sendiri. Detail dan panduan lebih lanjut tentang menentukan persyaratan interoperabilitas untuk berbagai solusi dapat ditemukan di Bagian III,Bab 25.

Kelayakan arsitektur tunggal perusahaan untuk setiap fungsi atau tujuan bisnis dapat ditolak karena terlalu rumit dan berat. Dalam keadaan ini disarankan agar sejumlah Arsitektur Perusahaan yang berbeda ada di seluruh perusahaan. Arsitektur Perusahaan ini berfokus pada kerangka waktu tertentu, segmen atau fungsi bisnis, dan persyaratan organisasi tertentu. Dalam kasus seperti itu kita perlu membuat Arsitektur Perusahaan menyeluruh sebagai "federasi" dari Arsitektur Perusahaan ini. Cara yang efektif untuk mengelola dan mengeksploitasi Arsitektur Perusahaan ini adalah dengan mengadopsi model terbitkan dan berlangganan yang memungkinkan arsitektur dibawa di bawah kerangka tata kelola. Dalam model seperti itu, pengembang arsitektur dan konsumen arsitektur dalam proyek (sisi penawaran dan permintaan pekerjaan arsitektur) menandatangani kerangka tata kelola yang saling menguntungkan yang memastikan bahwa:

* ■ Material arsitektur berkualitas baik, up-to-date, fit-for-purpose, dan dipublikasikan (ditelaah dan disetujui untuk dipublikasikan)
* ■ Penggunaan material arsitektur dapat dipantau, dan kepatuhan terhadap standar, model, dan prinsip dapat diperlihatkan, melalui:
1. — Proses Penilaian Kepatuhan yang menjelaskan langganan pengguna, dan menilai tingkat kepatuhan mereka
2. — Proses dispensasi yang dapat memberikan dispensasi dari kepatuhan terhadap standar arsitektur dan pedoman dalam kasus tertentu (biasanya dengan keharusan bisnis yang kuat)

Teknik publikasi dan berlangganan sedang dikembangkan sebagai bagian dari tata kelola TI umum dan khususnya untuk bidang Pertahanan.

### 4.5.2 Kedalaman (Depth)
Kehati-hatian harus diambil untuk menilai tingkat detail yang sesuai untuk ditangkap, berdasarkan tujuan penggunaan Arsitektur Perusahaan dan keputusan yang akan dibuat berdasarkan itu. Penting bahwa tingkat kedalaman yang konsisten dan setara diselesaikan di setiap domain arsitektur (bisnis, data, aplikasi, teknologi) yang termasuk dalam upaya arsitektur. Jika detail terkait dihilangkan, arsitektur mungkin tidak berguna. Jika detail yang tidak perlu disertakan, upaya arsitektur dapat melebihi waktu dan sumber daya yang tersedia, dan/atau arsitektur yang dihasilkan mungkin membingungkan atau berantakan. Mengembangkan arsitektur pada berbagai tingkat detail dalam suatu perusahaan dibahas lebih detail diBab 19.

Penting juga untuk memprediksi penggunaan arsitektur di masa depan sehingga, dalam keterbatasan sumber daya, arsitektur dapat disusun untuk mengakomodasi penyesuaian, perluasan, atau penggunaan ulang di masa mendatang. Kedalaman dan detail Enterprise Architecture harus cukup untuk tujuannya, dan tidak lebih.

Iterasi ADM akan membangun artefak dan kapabilitas yang dibuat selama iterasi sebelumnya.

Perlu mendokumentasikan semua model di perusahaan, hingga ke tingkat detail yang sesuai dengan kebutuhan siklus ADM saat ini. Kuncinya adalah memahami status pekerjaan arsitektur perusahaan, dan apa yang secara realistis dapat dicapai dengan sumber daya dan kompetensi yang tersedia, lalu berfokus pada mengidentifikasi dan memberikan nilai yang dapat dicapai. Nilai pemangku kepentingan adalah fokus utama: cakupan yang terlalu luas dapat menghalangi beberapa pemangku kepentingan (tidak ada laba atas investasi).

### 4.5.3 Jangka Waktu (Time Period)
ADM dijelaskan dalam satu siklus Visi Arsitektur, dan satu set Arsitektur Target (Bisnis, Data, Aplikasi, Teknologi) yang memungkinkan implementasi visi.

Dalam kasus seperti itu, pandangan yang lebih luas dapat diambil, di mana suatu perusahaan diwakili oleh beberapa contoh arsitektur yang berbeda (misalnya, strategis, segmen, kemampuan), masing-masing mewakili perusahaan pada titik waktu tertentu. Satu instance arsitektur akan mewakili status perusahaan saat ini ("sebagaimana adanya", atau garis dasar). Instance arsitektur lain, mungkin hanya didefinisikan sebagian, akan mewakili kondisi akhir target akhir ("visi"). In-between, perantara atau "Arsitektur Transisi" dapat ditentukan, masing-masing terdiri dari rangkaian Deskripsi Arsitektur Targetnya sendiri. Contoh bagaimana hal ini dapat dicapai diberikan di Bagian III,Bab 19.

Dengan pendekatan ini, pekerjaan Arsitektur Target dibagi menjadi dua atau lebih tahapan terpisah:
1. Pertama, kembangkan Deskripsi Arsitektur Target untuk keseluruhan sistem (skala besar), yang menunjukkan respons terhadap tujuan dan perhatian pemangku kepentingan untuk jangka waktu yang relatif jauh (misalnya, periode enam tahun).
2. Kemudian kembangkan satu atau lebih deskripsi "Arsitektur Transisi", sebagai inkremen atau dataran tinggi, masing-masing sejalan dan menyatu dengan Deskripsi Arsitektur Target, dan menjelaskan spesifikasi inkremen yang bersangkutan.

Dalam pendekatan seperti itu, Arsitektur Target bersifat evolusioner, dan memerlukan peninjauan dan pembaruan berkala sesuai dengan kebutuhan bisnis yang berkembang dan perkembangan teknologi, sedangkan Arsitektur Transisi (menurut desain) bersifat inkremental, dan pada prinsipnya tidak boleh berkembang selama fase implementasi kenaikan, untuk menghindari sindrom "target bergerak". Ini, tentu saja, hanya mungkin jika jadwal pelaksanaannya dikontrol dengan ketat dan relatif singkat (biasanya kurang dari dua tahun).

Arsitektur Target tetap relatif umum, dan karena itu kurang rentan terhadap keusangan dibandingkan Arsitektur Transisi. Mereka hanya mewujudkan keputusan arsitektur strategis utama, yang harus disetujui oleh para pemangku kepentingan sejak awal, sedangkan keputusan arsitektur terperinci dalam Arsitektur Transisi sengaja ditunda sejauh mungkin (yaitu sebelum implementasi) untuk meningkatkan daya tanggap.tatap mukateknologi dan produk baru.

Perusahaan berkembang dengan bermigrasi ke masing-masing Arsitektur Transisi ini secara bergantian. Saat setiap Arsitektur Transisi diimplementasikan, perusahaan mencapai kondisi operasional yang konsisten menuju visi akhir. Namun, visi ini sendiri diperbarui secara berkala untuk mencerminkan perubahan dalam lingkungan bisnis dan teknologi, dan efeknya mungkin tidak pernah benar-benar tercapai, seperti yang dijelaskan di awal. Seluruh proses berlanjut selama perusahaan ada dan terus berubah.

Perincian Deskripsi Arsitektur ke dalam keluarga produk arsitektur terkait tentu saja membutuhkan manajemen yang efektif dari himpunan dan hubungan mereka.

### 4.5.4 Arsitektur Domain (Architecture Domains)

Arsitektur Perusahaan yang lengkap harus menangani keempat domain arsitektur (bisnis, data, aplikasi, teknologi), tetapi realitas kendala sumber daya dan waktu sering kali berarti tidak ada cukup waktu, dana, atau sumber daya untuk membangun sistem top-down, all-inclusive. Deskripsi Arsitektur yang mencakup keempat domain arsitektur.

Deskripsi arsitektur biasanya akan dibangun dengan tujuan khusus — serangkaian penggerak bisnis tertentu yang mendorong pengembangan arsitektur — dan mengklarifikasi masalah spesifik yang ingin dieksplorasi oleh Deskripsi Arsitektur, dan pertanyaan yang diharapkan untuk help answer, merupakan bagian penting dari fase awal ADM.

Misalnya, jika tujuan dari upaya arsitektur tertentu adalah untuk mendefinisikan dan memeriksa pilihan teknologi untuk mencapai kemampuan tertentu, dan proses bisnis fundamental tidak terbuka untuk modifikasi, maka Arsitektur Bisnis lengkap mungkin tidak diperlukan. Namun, karena Arsitektur Data, Aplikasi, dan Teknologi dibangun di atas Arsitektur Bisnis, Arsitektur Bisnis masih perlu dipikirkan dan dipahami.

Sementara keadaan terkadang menentukan membangun Deskripsi Arsitektur yang tidak mengandung keempat domain arsitektur, harus dipahami bahwa arsitektur seperti itu, menurut definisi, tidak dapat menjadi Arsitektur Perusahaan yang lengkap. Salah satu risikonya adalah kurangnya konsistensi dan karenanya kemampuan untuk berintegrasi. Integrasi harus datang kemudian — dengan biaya dan risikonya sendiri — atau risiko dan pertukaran yang terlibat dalam tidak mengembangkan arsitektur yang lengkap dan terintegrasi perlu diartikulasikan oleh arsitek, dan dikomunikasikan kepada dan dipahami oleh manajemen perusahaan.

## 4.6 Integrasi Arsitektur (Architecture Integration)
Arsitektur yang dibuat untuk mengatasi subset masalah dalam suatu perusahaan memerlukan kerangka acuan yang konsisten sehingga dapat dianggap sebagai hasil kelompok dan juga poin. Dimensi yang digunakan untuk menentukan batas ruang lingkup arsitektur tunggal (misalnya, tingkat detail, domain arsitektur, dll.) biasanya merupakan dimensi yang sama yang harus diperhatikan saat mempertimbangkan integrasi banyak arsitektur.Gambar 4-2menggambarkan bagaimana berbagai jenis arsitektur perlu hidup berdampingan.

Saat ini, keadaan seni sedemikian rupa sehingga integrasi arsitektur dapat dicapai hanya pada ujung bawah dari spektrum integrasi. Faktor kunci yang perlu dipertimbangkan adalah perincian dan tingkat detail di setiap artefak, dan kematangan standar untuk pertukaran deskripsi arsitektural.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/5f22f767-60cc-4c1c-8205-1a988f97eec7)

Ketika organisasi menangani tema umum (seperti Service-Oriented Architecture (SOA), dan infrastruktur informasi terintegrasi), dan model data universal dan struktur data standar muncul, integrasi menuju spektrum kelas atas akan difasilitasi. Namun, akan selalu ada kebutuhan akan tata kelola standar yang efektif untuk mengurangi kebutuhan akan koordinasi manual dan penyelesaian konflik.

## 4.7 Ringkasan
TOGAF ADM mendefinisikan urutan yang direkomendasikan untuk berbagai fase dan langkah yang terlibat dalam pengembangan arsitektur, tetapi tidak dapat merekomendasikan ruang lingkup — hal ini harus ditentukan oleh organisasi itu sendiri, mengingat bahwa urutan pengembangan yang direkomendasikan dalam proses ADM adalah iteratif, dengan kedalaman dan luasnya ruang lingkup dan kiriman meningkat dengan setiap iterasi. Setiap iterasi akan menambahkan sumber daya ke Repositori Arsitektur organisasi.

Sementara kerangka kerja lengkap berguna (memang, penting) untuk diingat sebagai tujuan akhir jangka panjang, dalam praktiknya ada keputusan penting yang harus dibuat untuk ruang lingkup upaya Arsitektur Perusahaan tertentu. Karena itu, sangat penting untuk memahami dasar di mana keputusan pelingkupan dibuat, dan untuk menetapkan ekspektasi yang tepat untuk tujuan upaya tersebut.

Pedoman utama adalah fokus pada apa yang menciptakan nilai bagi perusahaan, dan untuk memilih ruang lingkup horizontal dan vertikal, dan periode waktu yang sesuai. Apakah ini pertama kali atau tidak, pahamilah bahwa latihan ini akan diulangi, dan pengulangan di masa mendatang akan dibangun di atas apa yang sedang dibuat dalam upaya saat ini, menambah lebar dan kedalaman yang lebih besar.

***
# Bab 5 Fase Pendahuluan (Preliminary Phase)
Bab ini menjelaskan kegiatan persiapan dan inisiasi yang diperlukan untuk memenuhi arahan bisnis untuk Arsitektur Perusahaan baru, termasuk definisi kerangka kerja Arsitektur Khusus Organisasi dan definisi prinsip.
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/0c6696ec-6359-4016-882d-e1eb3e186352)

## 5.1 Tujuan (Objectives)
Tujuan dari Tahap Pendahuluan adalah untuk:
1. Tentukan Kemampuan Arsitektur yang diinginkan oleh organisasi:
* Tinjau konteks organisasi untuk melakukan Enterprise Architecture
* Identifikasi dan ruang lingkup elemen organisasi perusahaan yang dipengaruhi oleh Kemampuan Arsitektur
* Identifikasi kerangka kerja, metode, dan proses yang ditetapkan yang bersinggungan dengan Kemampuan Arsitektur
* Menetapkan target Capability Maturity

2. Menetapkan Kemampuan Arsitektur:
* Mendefinisikan dan menetapkan Model Organisasi untuk Arsitektur Perusahaan
* Tetapkan dan tetapkan proses dan sumber daya terperinci untuk Tata Kelola Arsitektur
* Pilih dan terapkan alat yang mendukung Kemampuan Arsitektur
* Tentukan Prinsip Arsitektur


## 5.2 Masukan (Inputs)
Bagian ini mendefinisikan input ke Tahap Pendahuluan.

### 5.2.1 Bahan Referensi di Luar Perusahaan (Reference Materials External to the Enterprise)
* Perpustakaan TOGAF
* Kerangka kerja arsitektur lainnya, jika diperlukan

### 5.2.2 Input Non-Arsitektural (Non-Architectural Inputs)
* Dewan strategi dan rencana bisnis dewan, strategi bisnis, strategi TI, prinsip bisnis, tujuan bisnis, dan penggerak bisnis, jika sudah ada sebelumnya
* Kerangka kerja utama yang beroperasi dalam bisnis; misalnya, manajemen proyek/portofolio
* Tata kelola dan kerangka hukum, termasuk strategi Tata Kelola Arsitektur, jika sudah ada sebelumnya
* Kemampuan arsitektur
* Kemitraan dan perjanjian kontrak

### 5.2.3 Input Arsitektur
Model yang sudah ada sebelumnya untuk mengoperasikan Enterprise Architecture Capability dapat digunakan sebagai dasar untuk Tahap Awal. Input akan mencakup:

* Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk: 
1. —  Lingkup organisasi yang terkena dampak
1. — Penilaian kematangan, kesenjangan, dan pendekatan resolusi
1. — Peran dan tanggung jawab untuk tim arsitektur
1. — Kebutuhan anggaran
1. — Strategi tata kelola dan dukungan

* Kerangka Arsitektur yang ada, jika ada, termasuk:
1. — Metode arsitektur
1. — Konten arsitektur
1. — Alat yang dikonfigurasi dan digunakan
1. — Prinsip Arsitektur
1. — Repositori Arsitektur

## 5.3 Langkah
TOGAF ADM adalah metode generik, dimaksudkan untuk digunakan oleh berbagai perusahaan yang berbeda, dan dalam hubungannya dengan berbagai kerangka kerja arsitektur lainnya, jika diperlukan. Oleh karena itu, Fase Pendahuluan melibatkan melakukan pekerjaan yang diperlukan untuk memulai dan mengadaptasi ADM untuk menentukan kerangka kerja khusus organisasi. Masalah yang terkait dengan mengadaptasi ADM ke konteks organisasi tertentu dibahas secara rinci di Bagian 4.3.

Tingkat detail yang dibahas dalam Fase Awal akan tergantung pada ruang lingkup dan tujuan dari upaya arsitektur secara keseluruhan.

Urutan langkah-langkah dalam Fase Pendahuluan serta waktu dimulai dan diselesaikannya secara formal harus disesuaikan dengan situasi yang dihadapi sesuai dengan Tata Kelola Arsitektur yang ditetapkan.

Langkah-langkah dalam Tahap Pendahuluan adalah sebagai berikut:
* Cakupan organisasi perusahaan yang terkena dampak (lihat Bagian 5.3.1)
* Konfirmasi tata kelola dan kerangka dukungan (lihat Bagian 5.3.2)
* Mendefinisikan dan membentuk tim dan organisasi Enterprise Architecture (lihat Bagian 5.3.3)
* Identifikasi dan tetapkan Prinsip Arsitektur (lihat Bagian 5.3.4)
* Sesuaikan kerangka kerja TOGAF dan, jika ada, kerangka kerja arsitektur lain yang dipilih (lihat Bagian 5.3.5)
* Kembangkan strategi dan rencana implementasi untuk alat dan teknik (lihatBagian 5.3.6)

### 5.3.1 Cakupan Organisasi Perusahaan yang Terkena Dampak
* Identifikasi perusahaan inti (unit) — mereka yang paling terpengaruh dan mencapai nilai tertinggi dari pekerjaan
* Identifikasi perusahaan lunak (unit) — mereka yang akan melihat perubahan pada kemampuan mereka dan bekerja dengan unit inti tetapi sebaliknya tidak terpengaruh secara langsung
* Identifikasi perusahaan yang diperluas (unit) — unit-unit di luar perusahaan lingkup yang akan terpengaruh dalam Arsitektur Perusahaan mereka sendiri
* Identifikasi masyarakat yang terlibat (perusahaan) — para pemangku kepentingan yang akan terkena dampak dan yang berada dalam kelompok masyarakat
* Identifikasi tata kelola yang terlibat, termasuk kerangka hukum dan geografi (perusahaan)

### 5.3.2 Konfirmasi Tata Kelola dan Kerangka Dukungan
Kerangka arsitektur akan membentuk batu kunci untuk rasa (terpusat atau federasi, ringan atau berat, dll.) Organisasi dan pedoman Tata Kelola Arsitektur yang perlu dikembangkan. Bagian dari keluaran utama dari fase ini adalah kerangka kerja untuk Tata Kelola Arsitektur. Kita perlu memahami bagaimana materi arsitektural (standar, pedoman, model, laporan kepatuhan, dll.) dibawa ke bawah tata kelola; yaitu, jenis karakteristik repositori tata kelola apa yang akan diperlukan, hubungan dan pencatatan status apa yang diperlukan untuk memastikan proses tata kelola mana (dispensasi, kepatuhan, pengambilan, pensiun, dll.) yang memiliki kepemilikan artefak arsitektural.

Sepertinya model tata kelola dan dukungan organisasi yang ada perlu diubah untuk mendukung kerangka arsitektur yang baru diadopsi.

Untuk mengelola perubahan organisasi yang diperlukan untuk mengadopsi kerangka kerja arsitektur baru, model tata kelola dan dukungan perusahaan saat ini perlu dinilai untuk memahami keseluruhan bentuk dan kontennya. Selain itu, sponsor dan pemangku kepentingan untuk arsitektur perlu dikonsultasikan tentang dampak potensial yang dapat terjadi.

Setelah menyelesaikan langkah ini, titik sentuh arsitektur dan kemungkinan dampaknya harus dipahami dan disetujui oleh pemangku kepentingan terkait.

### 5.3.3 Menentukan dan Menetapkan Tim dan Organisasi Arsitektur Perusahaan
* Tentukan perusahaan yang ada dan kemampuan bisnis
* Lakukan penilaian kematangan Enterprise Architecture/perubahan bisnis, jika diperlukan
* Mengidentifikasi kesenjangan di area kerja yang ada
* Alokasikan peran dan tanggung jawab utama untuk manajemen dan tata kelola Enterprise Architecture Capability
* Tetapkan permintaan untuk perubahan pada program dan proyek bisnis yang ada:
1. Menginformasikan Arsitektur Perusahaan yang ada dan pekerjaan arsitektur TI tentang persyaratan pemangku kepentingan
1. Meminta penilaian dampak pada rencana dan pekerjaan mereka
1. Mengidentifikasi bidang minat umum
1. Mengidentifikasi perbedaan kritis dan konflik kepentingan
1. Menghasilkan permintaan untuk perubahan pada aktivitas pemangku kepentingan

* Menentukan kendala pada pekerjaan Enterprise Architecture
* Tinjau dan setujui dengan sponsor dan dewan
* Menilai kebutuhan anggaran

### 5.3.4 Mengidentifikasi dan Menetapkan Prinsip Arsitektur
Prinsip Arsitektur (lihat Bagian III,Bab 20) didasarkan pada prinsip-prinsip bisnis dan sangat penting dalam menetapkan fondasi Tata Kelola Arsitektur. Setelah konteks organisasi dipahami, tentukan seperangkat Prinsip Arsitektur yang sesuai untuk perusahaan.

### 5.3.5 Menyesuaikan Kerangka TOGAF dan, jika ada, Kerangka Arsitektur Terpilih Lainnya
Pada langkah ini, tentukan apa yang diperlukan untuk menyesuaikan kerangka TOGAF. Pertimbangkan kebutuhan untuk:
* Menjahit Terminologi  (Terminology Tailoring): praktisi arsitektur harus menggunakan terminologi yang umumnya dipahami di seluruh perusahaan

Penjahit harus menghasilkan seperangkat terminologi yang disepakati untuk deskripsi konten arsitektur. Pertimbangan harus diberikan pada pembuatan Glosarium Perusahaan, untuk diperbarui selama proses arsitektur.

* Penjahit Proses (Process Tailoring:): TOGAF ADM menyediakan proses generik untuk menjalankan arsitektur

Penyesuaian proses memberikan peluang untuk menghapus tugas yang sudah dilakukan di tempat lain dalam organisasi, menambahkan tugas khusus organisasi (seperti pos pemeriksaan khusus), dan menyelaraskan proses ADM dengan kerangka kerja proses eksternal dan titik kontak. Titik sentuh utama yang harus ditangani akan mencakup:
1. — Tautan ke proses manajemen portofolio (proyek dan layanan).
1. — Tautan ke siklus hidup proyek
1. — Tautan ke proses serah terima operasi
1. — Tautan ke proses manajemen operasional (termasuk manajemen konfigurasi, manajemen perubahan, dan manajemen layanan)
1. — Kaitan dengan proses pengadaan

* Penjahit Konten(Content Tailoring): menggunakan TOGAF Architecture Content Framework dan Enterprise Continuum sebagai dasar, menyesuaikan struktur konten dan pendekatan klasifikasi memungkinkan pengadopsian kerangka kerja konten pihak ketiga dan juga memungkinkan penyesuaian kerangka kerja untuk mendukung persyaratan khusus organisasi

### 5.3.6 Menyusun Strategi dan Rencana Implementasi Alat dan Teknik

Ada banyak alat dan teknik yang dapat digunakan untuk mengembangkan Arsitektur Perusahaan di banyak domain. Pengembangan strategi alat direkomendasikan yang mencerminkan pemahaman dan tingkat formalitas yang dibutuhkan oleh pemangku kepentingan perusahaan. Konten arsitektur akan sangat bergantung pada skala, kecanggihan, dan budaya pemangku kepentingan dan Kemampuan Arsitektur dalam organisasi. Strategi alat yang mengakui persyaratan artikulasi pemangku kepentingan akan memungkinkan pengambilan keputusan yang lebih efektif dan cepat oleh pemangku kepentingan dan kepemilikan mereka atas artefak.

Strategi tersebut harus mencakup teknik manajemen, manajemen keputusan, teknik bengkel, pemodelan bisnis, pemodelan infrastruktur terperinci, produk kantor, bahasa, dan manajemen penyimpanan serta alat arsitektur yang lebih formal. Misalnya, teknik Balanced Scorecard adalah alat pengukuran kinerja praktik terbaik yang digunakan oleh sekolah bisnis dan banyak organisasi yang dapat digunakan dengan sukses dalam proyek arsitektur.

Implementasi strategi alat mungkin didasarkan pada desktop umum dan alat kantor atau mungkin didasarkan pada penyebaran yang disesuaikan dari alat manajemen dan arsitektur khusus. Manajemen perubahan dari hasil artefak adalah pertimbangan utama dan tingkat kontrol manajemen dan tata kelola artefak perlu dipertimbangkan. Akses ke keputusan perlu dikelola dengan hati-hati karena banyak artefak mungkin berisi informasi sensitif. Oleh karena itu implementasi alat, akses, dan keamanan konten perlu mencerminkan persyaratan sensitivitas.

Isu standardisasi alat dibahas pada Bagian V,Bab 38.

## 5.4 Keluaran

Output dari Tahap Pendahuluan dapat mencakup, tetapi tidak terbatas pada:
1. Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk: 
* Lingkup organisasi yang terkena dampak
* Penilaian kematangan, kesenjangan, dan pendekatan resolusi
* Peran dan tanggung jawab untuk tim arsitektur
* Kendala pada pekerjaan arsitektur
* Kebutuhan anggaran
* Strategi tata kelola dan dukungan
2. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
* Metode arsitektur yang disesuaikan
* Konten arsitektur yang disesuaikan (kiriman dan artefak)
* Prinsip Arsitektur (lihat Bagian IV,Bagian 32.2.4)
* Alat yang dikonfigurasi dan digunakan
3. Repositori Arsitektur Awal (lihat Bagian IV,Bagian 32.2.5), diisi dengan konten framework
4. Penyajian kembali, atau referensi ke, prinsip bisnis, tujuan bisnis, dan penggerak bisnis (lihat Bagian IV,Bagian 32.2.9)
5. Permintaan Pekerjaan Arsitektur (opsional) (lihat Bagian IV,Bagian 32.2.17)
6. Kerangka Tata Kelola Arsitektur (lihat (Bagian VI,Bagian 44.2)

Output dapat mencakup beberapa atau semua hal berikut:
1. Katalog:
* Katalog prinsip



## 5.5 Pendekatan
Fase Pendahuluan ini adalah tentang mendefinisikan "di mana, apa, mengapa, siapa, dan bagaimana kami melakukan arsitektur" di perusahaan yang bersangkutan. Aspek utamanya adalah sebagai berikut:

* Mendefinisikan perusahaan
* Mengidentifikasi pendorong dan elemen kunci dalam konteks organisasi
* Mendefinisikan persyaratan untuk pekerjaan arsitektur
* Mendefinisikan Prinsip Arsitektur yang akan menginformasikan setiap pekerjaan arsitektur
* Menentukan framework yang akan digunakan
* Mendefinisikan hubungan antara kerangka kerja manajemen
* Mengevaluasi kematangan Enterprise Architecture

Enterprise Architecture memberikan pandangan strategis dari atas ke bawah dari suatu organisasi untuk memungkinkan para eksekutif, perencana, arsitek, dan insinyur untuk mengkoordinasikan, mengintegrasikan, dan melakukan aktivitas mereka secara koheren. Kerangka Arsitektur Perusahaan menyediakan konteks strategis di mana tim ini dapat beroperasi.

Oleh karena itu, mengembangkan Arsitektur Perusahaan bukanlah kegiatan tersendiri dan Arsitek Perusahaan perlu mengenali interoperabilitas antara kerangka kerja mereka dan bagian bisnis lainnya.

Tujuan dan aspirasi bisnis yang strategis, sementara, dan taktis perlu dipenuhi. Demikian pula, Arsitektur Perusahaan perlu mencerminkan persyaratan ini dan memungkinkan pengoperasian disiplin arsitektur pada berbagai tingkatan dalam organisasi.

Bergantung pada skala perusahaan dan tingkat komitmen anggaran untuk disiplin Arsitektur Perusahaan, sejumlah pendekatan dapat diadopsi untuk membagi atau mempartisi tim arsitektur, proses, dan penyampaian. Pendekatan untuk partisi arsitektur dibahas di Bagian V,Bab 36. Fase Pendahuluan harus digunakan untuk menentukan pendekatan yang diinginkan untuk mempartisi dan untuk menetapkan landasan bagi pendekatan yang dipilih untuk dipraktikkan

Fase Pendahuluan dapat ditinjau kembali, dari fase Visi Arsitektur (lihat Bagian III,Bab 18), untuk memastikan bahwa Kemampuan Arsitektur organisasi cocok untuk mengatasi masalah arsitektur tertentu.

### 5.5.1 Perusahaan
Salah satu tantangan utama Enterprise Architecture adalah lingkup perusahaan.

Cakupan perusahaan, dan apakah itu federasi, akan menentukan pemangku kepentingan yang akan memperoleh manfaat paling banyak dari Kemampuan Arsitektur Perusahaan. Sangat penting bahwa sponsor ditunjuk pada tahap ini untuk memastikan bahwa kegiatan yang dihasilkan memiliki sumber daya untuk dilanjutkan dan dukungan yang jelas dari manajemen bisnis. Perusahaan dapat mencakup banyak organisasi dan tugas sponsor adalah untuk memastikan bahwa semua pemangku kepentingan disertakan dalam mendefinisikan, membangun, dan menggunakan Kemampuan Arsitektur.

### 5.5.2 Konteks Organisasi
Untuk membuat keputusan yang efektif dan terinformasi tentang kerangka arsitektur yang akan digunakan dalam perusahaan tertentu, perlu untuk memahami konteks seputar kerangka arsitektur. Area khusus yang perlu dipertimbangkan meliputi:

1. Model komersial untuk Arsitektur Perusahaan dan rencana anggaran untuk kegiatan Arsitektur Perusahaan; di mana tidak ada rencana seperti itu, Tahap Pendahuluan harus digunakan untuk mengembangkan rencana anggaran
2.  Para pemangku kepentingan untuk arsitektur di perusahaan; masalah dan perhatian utama mereka
3. Niat dan budaya organisasi, sebagaimana ditangkap dalam arahan bisnis dewan, keharusan bisnis, strategi bisnis, prinsip bisnis, tujuan bisnis, dan penggerak bisnis
4. Proses terkini yang mendukung pelaksanaan perubahan dan operasi perusahaan, termasuk struktur proses dan juga tingkat ketelitian dan formalitas yang diterapkan dalam organisasi

Area untuk fokus harus mencakup:
 * — Metode saat ini untuk deskripsi arsitektur
 * — Kerangka kerja dan metode manajemen proyek saat ini
 * — Kerangka kerja dan metode manajemen sistem saat ini
 * — Proses dan metode manajemen portofolio proyek saat ini
 * — Proses dan metode manajemen portofolio aplikasi saat ini
 * — Proses dan metode manajemen portofolio teknologi saat ini
 * — Proses dan metode manajemen portofolio informasi terkini
 * — Kerangka kerja dan metode desain dan pengembangan sistem saat ini

5. Lanskap Arsitektur Baseline, termasuk keadaan perusahaan dan juga bagaimana lanskap saat ini direpresentasikan dalam bentuk dokumentasi
6. Keterampilan dan kemampuan perusahaan dan organisasi tertentu yang akan mengadopsi kerangka kerja

Tinjauan konteks organisasi harus memberikan persyaratan berharga tentang cara menyesuaikan kerangka arsitektur dalam hal:
*  Tingkat formalitas dan ketelitian yang akan diterapkan
*  Tingkat kecanggihan dan biaya yang dibutuhkan
*  Titik sentuh dengan organisasi, proses, peran, dan tanggung jawab lain
*  Fokus cakupan konten

### 5.5.3 Persyaratan Pekerjaan Arsitektur

Keharusan bisnis di balik pekerjaan Arsitektur Perusahaan mendorong persyaratan dan metrik kinerja untuk pekerjaan arsitektur. Mereka harus cukup jelas sehingga fase ini dapat mencakup hasil bisnis dan persyaratan sumber daya, dan menentukan garis besar persyaratan informasi bisnis perusahaan dan strategi terkait dari pekerjaan Arsitektur Perusahaan yang harus dilakukan. Misalnya, ini mungkin termasuk:

* Persyaratan bisnis
* Aspirasi budaya
* Maksud organisasi
* Niat strategis
* Prakiraan persyaratan keuangan

Elemen penting dari kebutuhan ini harus diartikulasikan sehingga sponsor dapat mengidentifikasi semua pembuat keputusan utama dan pemangku kepentingan yang terlibat dalam mendefinisikan dan menetapkan Kemampuan Arsitektur.

### 5.5.4 Prinsip

Fase Pendahuluan mendefinisikan Prinsip Arsitektur yang akan menjadi bagian dari kendala pada setiap pekerjaan arsitektur yang dilakukan di perusahaan. Isu-isu yang terlibat dalam hal ini dijelaskan dalam Bagian III,Bab 20.

Definisi Prinsip Arsitektur adalah dasar untuk pengembangan Arsitektur Perusahaan. Pekerjaan arsitektur diinformasikan oleh prinsip bisnis serta Prinsip Arsitektur. Prinsip Arsitektur itu sendiri biasanya juga sebagian didasarkan pada prinsip bisnis. Mendefinisikan prinsip bisnis biasanya terletak di luar lingkup fungsi arsitektur. Namun, tergantung pada bagaimana prinsip-prinsip tersebut didefinisikan dan disebarluaskan di dalam perusahaan, kumpulan Prinsip Arsitektur mungkin juga menyatakan kembali, atau merujuk silang ke kumpulan prinsip bisnis, tujuan bisnis, dan penggerak bisnis strategis yang didefinisikan di tempat lain dalam perusahaan. Dalam proyek arsitektur, arsitek biasanya perlu memastikan bahwa definisi prinsip bisnis, tujuan, dan pendorong strategis ini terkini, dan untuk mengklarifikasi area ambiguitas.

Masalah Tata Kelola Arsitektur terkait erat dengan Prinsip Arsitektur. Badan yang bertanggung jawab atas tata kelola biasanya juga bertanggung jawab untuk menyetujui Prinsip Arsitektur, dan untuk menyelesaikan masalah arsitektur. Isu-isu yang terlibat dalam tata kelola dijelaskan di Bagian VI,Bab 44.

### 5.5.5 Kerangka Manajemen

Metode Pengembangan Arsitektur TOGAF (ADM) adalah metode generik, dimaksudkan untuk digunakan oleh perusahaan di berbagai jenis industri dan geografi. Ini juga dirancang untuk digunakan dengan berbagai kerangka kerja Arsitektur Perusahaan lainnya, jika diperlukan (walaupun dapat digunakan dengan baik dengan sendirinya, tanpa adaptasi).

Kerangka TOGAF harus hidup berdampingan dengan dan meningkatkan kemampuan operasional kerangka kerja manajemen lain yang ada dalam organisasi mana pun baik secara formal maupun informal. Selain kerangka kerja ini, sebagian besar organisasi memiliki metode pengembangan solusi, yang sebagian besar memiliki komponen TI. Signifikansi sistem adalah bahwa mereka menyatukan berbagai domain (juga dikenal sebagai Orang, Proses, dan Material/Teknologi) untuk menghasilkan kemampuan bisnis.

Kerangka utama yang disarankan untuk dikoordinasikan dengan kerangka TOGAF adalah:
* Manajemen Kemampuan Bisnis Yang menentukan kapabilitas bisnis apa yang diperlukan untuk memberikan nilai bisnis termasuk definisi laba atas investasi dan ukuran kontrol/kinerja yang diperlukan
* Metode Manajemen Proyek/Portofolio Yang menentukan bagaimana perusahaan mengelola inisiatif perubahannya
* Metode Manajemen Operasi Yang menggambarkan bagaimana perusahaan menjalankan operasinya sehari-hari, termasuk TI
* Metode Pengembangan Solusi Yang memformalkan cara penyampaian sistem bisnis sesuai dengan struktur yang dikembangkan dalam arsitektur TI

Seperti yang diilustrasikan di Gambar 5-2, kerangka kerja ini tidak terpisah dan ada tumpang tindih yang signifikan antara mereka dan Manajemen Kemampuan Bisnis. Yang terakhir ini mencakup penyampaian nilai bisnis yang diukur dengan kinerja.

Signifikansi keseluruhan adalah bahwa Arsitek Perusahaan yang menerapkan kerangka TOGAF tidak dapat secara sempit berfokus pada implementasi TI, tetapi harus menyadari dampak arsitektur terhadap keseluruhan perusahaan.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/1ef2d06c-b656-4e5a-878e-66334bb34346)

(_Management Frameworks to Co-ordinate with the TOGAF Framework_)

Oleh karena itu, Fase Awal melibatkan melakukan pekerjaan yang diperlukan untuk mengadaptasi ADM untuk menentukan kerangka kerja khusus organisasi, menggunakan hasil TOGAF atau hasil kerja dari kerangka lain. Isu-isu yang terlibat dalam hal ini dibahas dalam Bagian 4.3.

### 5.5.6 Terkait Kerangka Manajemen

Gambar 5-3mengilustrasikan rangkaian ketergantungan yang lebih rinci antara berbagai kerangka kerja dan aktivitas perencanaan bisnis yang menggabungkan rencana dan arah strategis perusahaan. Arsitektur Perusahaan dapat digunakan untuk menyediakan struktur untuk semua inisiatif perusahaan, Kerangka Manajemen Portofolio dapat digunakan untuk memberikan komponen arsitektur, dan Kerangka Kerja Manajemen Operasi mendukung penggabungan komponen baru ini dalam infrastruktur perusahaan.

Perencana bisnis hadir sepanjang proses dan tidak mampu mendukung dan menegakkan arsitektur dengan mempertahankan persetujuan untuk sumber daya pada berbagai tahap perencanaan dan pengembangan.

Metodologi pengembangan solusi digunakan dalam Kerangka Kerja Manajemen Portofolio untuk merencanakan, membuat, dan mengirimkan komponen arsitektur yang ditentukan dalam piagam proyek dan portofolio. Kiriman ini termasuk, tetapi tidak secara eksklusif, TI; misalnya, gedung baru, keahlian baru, peralatan produksi, perekrutan, pemasaran, dan sebagainya. Enterprise Architecture berpotensi menyediakan konteks untuk semua aktivitas perusahaan.

Kerangka manajemen diperlukan untuk saling melengkapi dan bekerja dalam harmoni yang erat untuk kebaikan perusahaan.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/cf9cd5e5-4f66-4910-899a-99c5d52dd357)

Perencanaan bisnis di tingkat strategi memberikan arahan awal untuk Arsitektur Perusahaan. Pembaruan pada tingkat perencanaan tahunan memberikan tingkat panduan berkelanjutan yang lebih baik. Perencanaan berbasis kemampuan adalah salah satu dari banyak teknik populer untuk perencanaan bisnis.

Arsitektur Enterprise menyusun perencanaan bisnis ke dalam kerangka kerja terintegrasi yang menganggap perusahaan sebagai sistem atau sistem dari sistem. Pendekatan terpadu ini akan memvalidasi rencana bisnis dan dapat memberikan umpan balik yang berharga bagi para perencana perusahaan. Di beberapa organisasi, Arsitek Perusahaan telah dipindahkan atau bekerja sangat dekat dengan kelompok pengarah strategis. Pendekatan TOGAF memberikan kerangka kerja untuk Arsitektur Perusahaan.

Manajemen proyek/portofolio adalah kerangka pengiriman yang menerima arahan terstruktur dan terperinci yang memungkinkan mereka untuk merencanakan dan membangun apa yang diperlukan, mengetahui bahwa setiap pengiriman yang ditugaskan akan berada dalam konteks (yaitu, potongan teka-teki yang mereka berikan akan sesuai dengan teka-teki perusahaan yaitu Enterprise Architecture). Seringkali kerangka kerja ini didasarkan pada metodologi manajemen proyek Project Management Institute atau UK Office of Government Commerce (PRINCE2). Arsitektur proyek dan desain out-of-context yang terperinci seringkali didasarkan pada metodologi desain sistem.

Manajemen operasi menerima kiriman dan kemudian mengintegrasikan dan mempertahankannya dalam infrastruktur perusahaan. Seringkali layanan manajemen layanan TI didasarkan pada ISO/IEC 20000: 2011 atau BS15000 (ITIL).

### 5.5.7 Perencanaan Enterprise Architecture / Business Change Maturity Evaluation

Model Kematangan Kemampuan (dirinci dalam Bagian VI,Bab 45) adalah cara yang berguna untuk menilai kemampuan suatu perusahaan untuk menggunakan kemampuan yang berbeda.

Model Kematangan Kemampuan biasanya mengidentifikasi faktor-faktor terpilih yang diperlukan untuk melatih kemampuan. Kemampuan organisasi untuk mengeksekusi faktor-faktor tertentu memberikan ukuran kematangan dan dapat digunakan untuk merekomendasikan serangkaian langkah berurutan untuk meningkatkan kemampuan. Ini adalah penilaian yang memberi para eksekutif wawasan untuk meningkatkan kemampuan secara pragmatis.

Model kematangan Arsitektur Perusahaan yang baik mencakup karakteristik yang diperlukan untuk mengembangkan dan menggunakan Arsitektur Perusahaan. Organisasi dapat menentukan faktor mereka sendiri dan memperoleh model maturitas yang sesuai, tetapi disarankan untuk menggunakan model yang ada dan menyesuaikannya sesuai kebutuhan.

Ada beberapa model bagus, termasuk NASCIO, dan Model Kematangan Kemampuan Arsitektur Departemen Perdagangan AS.

Penggunaan Model Kematangan Kemampuan dirinci dalam Bagian VI,Bab 45.

Contoh lain termasuk Model Kematangan Arsitektur Perusahaan Federal AS. Meskipun model-model tersebut berasal dari pemerintah, namun model-model tersebut juga berlaku untuk industr


# Bab 6
# Fase A: Visi Arsitektur

Bab ini menjelaskan tahap awal dari Architecture Development Method (ADM). Ini mencakup informasi tentang menentukan ruang lingkup, mengidentifikasi pemangku kepentingan, membuat Visi Arsitektur, dan mendapatkan persetujuan.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/28d00a6f-ccda-49c1-b28a-40ad07763d21)

## 6.1 Tujuan
Tujuan Fase A adalah untuk:
* Kembangkan visi aspirasional tingkat tinggi dari kemampuan dan nilai bisnis yang akan disampaikan sebagai hasil dari Arsitektur Perusahaan yang diusulkan
* Mendapatkan persetujuan untuk Pernyataan Pekerjaan Arsitektur yang mendefinisikan program pekerjaan untuk mengembangkan dan menerapkan arsitektur yang diuraikan dalam Visi Arsitektur


## 6.2 Masukan
Bagian ini mendefinisikan input ke Fase A.

### 6.2.1 Bahan Referensi di Luar Perusahaan
* Bahan referensi arsitektur (lihat Bagian IV,Bagian 32.2.5)

### 6.2.2 Input Non-Arsitektural
* Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17)
* Prinsip bisnis, tujuan bisnis, dan pendorong bisnis (lihat Bagian IV,Bagian 32.2.9)


### 6.2.3 Input Arsitektur
* Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk: 
1. Lingkup organisasi yang terkena dampak
1. Penilaian kematangan, kesenjangan, dan pendekatan resolusi
1. Peran dan tanggung jawab untuk tim arsitektur
1. Kendala pada pekerjaan arsitektur
1. persyaratan penggunaan kembali
1. Kebutuhan anggaran
1. Permintaan perubahan
1. Strategi tata kelola dan dukungan

* Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
1. Metode arsitektur yang disesuaikan
1. Konten arsitektur yang disesuaikan (kiriman dan artefak)
1. Prinsip Arsitektur (lihat Bagian IV,Bagian 32.2.4), termasuk prinsip bisnis, jika sudah ada sebelumnya
1. Alat yang dikonfigurasi dan digunakan

* Repositori Arsitektur Terpopulasi (lihat Bagian IV,Bagian 32.2.5)—dokumentasi arsitektur yang ada (deskripsi kerangka kerja, deskripsi arsitektur, deskripsi garis dasar, ABB, dll.)

## 6.3 Langkah
Tingkat detail yang dibahas dalam Fase A akan bergantung pada ruang lingkup dan tujuan Permintaan Pekerjaan Arsitektur, atau subkumpulan ruang lingkup dan tujuan yang terkait dengan iterasi pengembangan arsitektur ini.

Urutan langkah-langkah dalam Fase A serta waktu dimulai dan diselesaikan secara formal harus disesuaikan dengan situasi yang dihadapi sesuai dengan Tata Kelola Arsitektur yang ditetapkan.

Langkah-langkah dalam Fase A adalah sebagai berikut:
1. Menetapkan proyek arsitektur (lihatBagian 6.3.1)
1. Identifikasi pemangku kepentingan, kekhawatiran, dan persyaratan bisnis (lihatBagian 6.3.2)
1. Konfirmasikan dan uraikan tujuan bisnis, pendorong bisnis, dan kendala (lihatBagian 6.3.3)
1. Mengevaluasi kemampuan (lihatBagian 6.3.4)
1. Menilai kesiapan untuk transformasi bisnis (lihatBagian 6.3.5)
1. Tentukan ruang lingkup (lihatBagian 6.3.6)
1. Konfirmasikan dan uraikan Prinsip Arsitektur, termasuk prinsip bisnis (lihatBagian 6.3.7)
1. Mengembangkan Visi Arsitektur (lihatBagian 6.3.8)
1. Tentukan proposisi nilai Arsitektur Target dan KPI (lihatBagian 6.3.9)
1. Identifikasi risiko transformasi bisnis dan aktivitas mitigasi (lihatBagian 6.3.10)
1. Menyusun Pernyataan Karya Arsitektur; persetujuan yang aman (lihatBagian 6.3.11)

### 6.3.1 Menetapkan Proyek Arsitektur
Enterprise Architecture adalah kemampuan bisnis; setiap siklus ADM biasanya harus ditangani sebagai proyek menggunakan kerangka kerja manajemen proyek perusahaan. Dalam beberapa kasus, proyek arsitektur akan berdiri sendiri. Dalam kasus lain, aktivitas arsitektur akan menjadi bagian dari aktivitas dalam proyek yang lebih besar. Dalam kedua kasus tersebut, aktivitas arsitektur harus direncanakan dan dikelola menggunakan praktik yang diterima untuk perusahaan.

Melakukan prosedur yang diperlukan untuk mengamankan pengakuan proyek, pengesahan manajemen perusahaan, dan dukungan serta komitmen manajemen lini yang diperlukan. Sertakan referensi ke kerangka kerja manajemen lain yang digunakan dalam perusahaan, jelaskan bagaimana proyek ini terkait dengan kerangka kerja tersebut.

### 6.3.2 Identifikasi Pemangku Kepentingan, Kekhawatiran, dan Persyaratan Bisnis
Identifikasi pemangku kepentingan utama dan perhatian/tujuan mereka, dan tentukan persyaratan bisnis utama yang akan ditangani dalam keterlibatan arsitektur. Keterlibatan pemangku kepentingan pada tahap ini dimaksudkan untuk mencapai tiga tujuan:
* Untuk mengidentifikasi kandidat komponen visi dan persyaratan yang akan diuji saat Architecture Vision dikembangkan
* Untuk mengidentifikasi batas ruang lingkup kandidat untuk keterlibatan untuk membatasi tingkat penyelidikan arsitektur yang diperlukan
* Untuk mengidentifikasi perhatian pemangku kepentingan, masalah, dan faktor budaya yang akan membentuk bagaimana arsitektur disajikan dan dikomunikasikan

Produk utama yang dihasilkan dari langkah ini adalah peta pemangku kepentingan untuk keterlibatan, yang menunjukkan pemangku kepentingan mana yang terlibat dalam keterlibatan, tingkat keterlibatan mereka, dan perhatian utama mereka (lihat Bagian III,Bagian 21.3DanBagian 21.4). Peta pemangku kepentingan digunakan untuk mendukung berbagai keluaran fase Architecture Vision, dan untuk mengidentifikasi:

* Perhatian dan sudut pandang yang relevan dengan proyek ini; ini ditangkap dalam Architecture Vision (lihat Bagian IV,Bagian 32.2.8)
* Pemangku kepentingan yang terlibat dalam proyek dan sebagai hasilnya membentuk titik awal Rencana Komunikasi (lihat Bagian IV,Bagian 32.2.12)
* Peran dan tanggung jawab utama dalam proyek, yang harus dimasukkan dalam Pernyataan Karya Arsitektur (lihat Bagian VI,Bagian 32.2.20)

Tugas kunci lainnya adalah mempertimbangkan pandangan dan sudut pandang arsitektur mana yang perlu dikembangkan untuk memenuhi berbagai persyaratan pemangku kepentingan. Seperti dijelaskan dalam Bagian III,Bab 21, pemahaman pada tahap ini pemangku kepentingan mana dan pandangan mana yang perlu dikembangkan adalah penting dalam menetapkan ruang lingkup keterlibatan.

Selama fase Architecture Vision, persyaratan baru yang dihasilkan untuk pekerjaan arsitektur masa depan dalam ruang lingkup persyaratan yang dipilih perlu didokumentasikan dalam Spesifikasi Persyaratan Arsitektur, dan persyaratan baru yang berada di luar ruang lingkup persyaratan yang dipilih harus dimasukkan ke Repositori Persyaratan untuk manajemen melalui proses Manajemen Persyaratan.


### 6.3.3 Mengkonfirmasi dan Menguraikan Sasaran Bisnis, Pendorong Bisnis, dan Kendala
Mengidentifikasi tujuan bisnis dan penggerak strategis organisasi.

Jika ini telah didefinisikan di tempat lain dalam perusahaan, pastikan bahwa definisi yang ada saat ini, dan klarifikasi area ambiguitas apa pun. Jika tidak, kembalilah ke pencetus Pernyataan Karya Arsitektur dan bekerjalah bersama mereka untuk menentukan hal-hal penting ini dan dapatkan pengesahan mereka oleh manajemen perusahaan.

Tetapkan kendala yang harus ditangani, termasuk kendala di seluruh perusahaan dan kendala khusus proyek (waktu, jadwal, sumber daya, dll.). Kendala seluruh perusahaan dapat diinformasikan oleh bisnis dan Prinsip Arsitektur yang dikembangkan pada Fase Awal atau diklarifikasi sebagai bagian dari Fase A.


### 6.3.4 Mengevaluasi Kemampuan
Penting untuk memahami kumpulan kemampuan dalam perusahaan. Satu bagian mengacu pada kemampuan perusahaan untuk mengembangkan dan mengkonsumsi arsitektur. Bagian kedua mengacu pada tingkat kemampuan dasar dan target perusahaan. Kesenjangan yang teridentifikasi dalam Kemampuan Arsitektur memerlukan iterasi antara Visi Arsitektur dan Fase Awal untuk memastikan bahwa Kemampuan Arsitektur cocok untuk mengatasi ruang lingkup proyek arsitektur (lihat Bagian III,Bab 18).

Langkah kunci setelah evaluasi model bisnis, atau artefak yang memperjelas prioritas strategi bisnis, adalah mengidentifikasi kemampuan bisnis yang diperlukan yang harus dimiliki perusahaan untuk bertindak berdasarkan prioritas strategis.

Penilaian rinci kesenjangan kemampuan bisnis termasuk dalam Fase B sebagai aspek inti dari Arsitektur Bisnis, di mana arsitek dapat membantu perusahaan memahami kesenjangan di seluruh bisnis, dari berbagai jenis, yang perlu ditangani dalam fase arsitektur selanjutnya.

Namun, dalam fase Architecture Vision, arsitek harus mempertimbangkan kemampuan perusahaan untuk mengembangkan Arsitektur Perusahaan itu sendiri, sebagaimana diperlukan dalam inisiatif khusus atau proyek yang sedang berjalan. Kesenjangan dalam kemampuan untuk maju melalui ADM, apakah berasal dari kekurangan keterampilan, informasi yang diperlukan, kelemahan proses, atau sistem dan alat, merupakan pertimbangan serius dalam visi apakah upaya arsitektur harus dilanjutkan. Arsitek dapat menemukan panduan diBagian 6.5untuk mengumpulkan kerangka kerja kemampuan bisnis yang ada untuk perusahaan dalam penilaian awal ini.

Kesenjangan, atau batasan, yang diidentifikasi dalam kemampuan perusahaan untuk mengeksekusi perubahan akan menginformasikan arsitek tentang deskripsi Arsitektur Target dan Rencana Implementasi dan Migrasi (lihat Bagian IV,Bagian 32.2.14) yang dibuat di Fase E dan Fase F. Langkah ini berupaya memahami kemampuan dan keinginan perusahaan pada tingkat abstraksi yang sesuai (lihatBab 19). Pertimbangan kesenjangan antara baseline dan kemampuan target perusahaan sangat penting. Menampilkan kapabilitas dasar dan target dalam konteks perusahaan secara keseluruhan dapat didukung dengan membuat diagram Rantai Nilai yang menunjukkan keterkaitan kapabilitas terkait. Hasil asesmen didokumentasikan dalam Asesmen Kemampuan (lihat (lihat Bagian IV,Bagian 32.2.10).


### 6.3.5 Menilai Kesiapan untuk Transformasi Bisnis
Penilaian Kesiapan Transformasi Bisnis dapat digunakan untuk mengevaluasi dan mengukur kesiapan organisasi untuk menjalani perubahan. Penilaian ini didasarkan pada penentuan dan analisis/penilaian terhadap serangkaian faktor kesiapan, sebagaimana diuraikan dalamBab 26.

Hasil penilaian kesiapan harus ditambahkan ke Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10). Hasil ini kemudian digunakan untuk membentuk ruang lingkup arsitektur, untuk mengidentifikasi aktivitas yang diperlukan dalam proyek arsitektur, dan untuk mengidentifikasi area risiko yang harus ditangani.

### 6.3.6 Menentukan Ruang Lingkup
Tetapkan apa yang ada di dalam dan apa yang berada di luar lingkup upaya Arsitektur Baseline dan Arsitektur Target, memahami bahwa baseline dan target tidak perlu dijelaskan pada tingkat detail yang sama. Dalam banyak kasus, baseline dijelaskan pada tingkat abstraksi yang lebih tinggi, sehingga tersedia lebih banyak waktu untuk menentukan target dengan detail yang memadai. Isu-isu yang terlibat dalam hal ini dibahas dalamBagian 4.5. Secara khusus, tentukan:

1. Luasnya cakupan perusahaan
1. Tingkat detail yang diperlukan
1. Karakteristik partisi arsitektur (lihat Bagian V,Bab 36untuk lebih jelasnya)
1. Domain arsitektur spesifik yang akan dicakup (bisnis, data, aplikasi, teknologi)
1. Jangka waktu jangka waktu yang dituju, ditambah jumlah dan luas jangka waktu antara
1. Aset arsitektur yang akan dimanfaatkan, atau dipertimbangkan untuk digunakan, dari Enterprise Continuum organisasi:
* Aset yang dibuat dalam iterasi sebelumnya dari siklus ADM dalam perusahaan
* Aset tersedia di tempat lain dalam industri (kerangka kerja lain, model sistem, model industri vertikal, dll.)



### 6.3.7 Menegaskan dan Menguraikan Prinsip Arsitektur, termasuk Prinsip Bisnis
Tinjau prinsip-prinsip di mana arsitektur akan dikembangkan. Prinsip Arsitektur biasanya didasarkan pada prinsip-prinsip yang dikembangkan sebagai bagian dari Fase Pendahuluan. Mereka dijelaskan, dan contoh yang diberikan, di Bagian III,Bab 20. Pastikan bahwa definisi yang ada saat ini, dan klarifikasi area ambiguitas apa pun. Jika tidak, kembalilah ke badan yang bertanggung jawab atas Tata Kelola Arsitektur dan bekerjalah bersama mereka untuk menentukan hal-hal penting ini untuk pertama kalinya dan dapatkan pengesahannya oleh manajemen perusahaan.

### 6.3.8 Mengembangkan Visi Arsitektur
Pemahaman tentang artefak yang diperlukan akan memungkinkan para pemangku kepentingan untuk mulai memperluas pengambilan keputusan mereka yang akan memandu fase selanjutnya. Keputusan ini perlu tercermin dalam peta pemangku kepentingan.

Pengembangan kebijakan dan keputusan strategis perlu ditangkap dalam fase ini agar pekerjaan selanjutnya dapat diukur; misalnya, keputusan dan metrik rasionalisasi, perolehan pendapatan, dan target yang memenuhi strategi bisnis. Ada juga area lain yang perlu ditangani; misalnya, Transformasi Digital dan strategi TI di mana keputusan tentang Visi Arsitektur akan memberikan kepemimpinan dan arahan bagi organisasi di fase selanjutnya.

Untuk Architecture Vision, direkomendasikan bahwa pertama-tama arsitektur keseluruhan diputuskan setelah menunjukkan bagaimana semua penyampaian domain arsitektur yang berbeda akan cocok bersama (berdasarkan tindakan yang dipilih).

Berdasarkan perhatian pemangku kepentingan, persyaratan kemampuan bisnis, ruang lingkup, kendala, dan prinsip, buat tampilan tingkat tinggi dari Arsitektur Baseline dan Target. Visi Arsitektur biasanya mencakup luasnya ruang lingkup yang diidentifikasi untuk proyek, pada tingkat tinggi. Teknik informal sering digunakan. Praktik umum adalah menggambar diagram konsep solusi sederhana yang mengilustrasikan secara ringkas komponen utama solusi dan bagaimana solusi tersebut akan menghasilkan manfaat bagi perusahaan.

Skenario bisnis adalah teknik yang tepat dan berguna untuk menemukan dan mendokumentasikan persyaratan bisnis, dan untuk mengartikulasikan Visi Arsitektur yang merespons persyaratan tersebut. Skenario bisnis juga dapat digunakan pada tingkat pekerjaan arsitektur yang lebih rinci (misalnya, dalam Fase B) dan dijelaskan dalam TOGAF.®Panduan Seri: Skenario Bisnis.

Langkah ini menghasilkan definisi awal dan tingkat yang sangat tinggi dari lingkungan dasar dan target, dari perspektif bisnis, sistem informasi, dan teknologi, seperti yang dijelaskan dalamBagian 6.4.

Versi awal arsitektur ini harus disimpan dalam Architecture Repository, diatur menurut standar dan pedoman yang ditetapkan dalam kerangka arsitektur.

### 6.3.9 Menentukan Proposisi Nilai Arsitektur Target dan KPI
* Kembangkan kasus bisnis untuk arsitektur dan perubahan yang diperlukan
* Menghasilkan proposisi nilai untuk masing-masing kelompok pemangku kepentingan
* Menilai dan menentukan persyaratan pengadaan
* Tinjau dan setujui proposisi nilai dengan sponsor dan pemangku kepentingan terkait
* Tentukan metrik dan ukuran kinerja yang akan dibangun ke dalam Arsitektur Perusahaan untuk memenuhi kebutuhan bisnis
* Menilai risiko bisnis (lihat Bagian III,Bab 27)

Keluaran dari kegiatan ini harus dimasukkan ke dalam Pernyataan Karya Arsitektur agar kinerja dapat dilacak dengan tepat.

### 6.3.10 Identifikasi Risiko Transformasi Bisnis dan Aktivitas Mitigasi
Identifikasi risiko yang terkait dengan Visi Arsitektur dan nilai tingkat risiko awal (misalnya bencana, kritis, marjinal, atau dapat diabaikan) dan potensi frekuensi yang terkait dengannya. Tetapkan strategi mitigasi untuk setiap risiko. Kerangka manajemen risiko dijelaskan dalam Bagian III,Bab 27

Ada dua tingkat risiko yang harus diperhatikan, yaitu:
* Tingkat Risiko Awal: kategorisasi risiko sebelum menentukan dan menerapkan tindakan mitigasi
* Tingkat Residu Risiko: kategorisasi risiko setelah implementasi tindakan mitigasi (jika ada)

Kegiatan mitigasi risiko harus dipertimbangkan untuk dimasukkan dalam Pernyataan Pekerjaan Arsitektur.

### 6.3.11 Menyusun Pernyataan Karya Arsitektur; Persetujuan Aman
Menilai produk kerja yang harus diproduksi (dan kapan) terhadap serangkaian persyaratan kinerja bisnis. Ini akan melibatkan memastikan bahwa:

* Metrik kinerja dibangun ke dalam produk kerja
* Tersedia produk kerja terkait kinerja khusus

Kemudian, kegiatan akan meliputi:
1. Mengidentifikasi produk kerja baru yang perlu diubah
1. Memberikan arahan tentang produk kerja yang ada, termasuk blok penyusun, yang perlu diubah dan memastikan bahwa semua aktivitas dan ketergantungan pada hal ini terkoordinasi
1. Identifikasi dampak perubahan pada produk kerja lain dan ketergantungan pada aktivitas mereka
1. Berdasarkan tujuan, fokus, ruang lingkup, dan kendala, tentukan domain arsitektur mana yang harus dikembangkan, sampai tingkat detail apa, dan tampilan arsitektur mana yang harus dibangun
1. Menilai persyaratan dan ketersediaan sumber daya untuk melakukan pekerjaan dalam skala waktu yang diperlukan; ini akan mencakup mengikuti metode perencanaan organisasi dan produk kerja untuk menghasilkan rencana pelaksanaan siklus ADM
1. Perkirakan sumber daya yang dibutuhkan, kembangkan peta jalan dan jadwal untuk pengembangan yang diusulkan, dan dokumentasikan semua ini dalam Pernyataan Karya Arsitektur
1. Tentukan metrik kinerja yang harus dipenuhi selama siklus ADM ini oleh tim Arsitektur Perusahaan
1. Kembangkan Rencana Komunikasi Arsitektur Perusahaan spesifik dan tunjukkan di mana, bagaimana, dan kapan Arsitek Perusahaan akan berkomunikasi dengan pemangku kepentingan, termasuk kelompok afinitas dan komunitas, tentang kemajuan pengembangan Arsitektur Perusahaan
1. Tinjau dan setujui rencana dengan sponsor, dan dapatkan persetujuan resmi Pernyataan Pekerjaan Arsitektur di bawah prosedur tata kelola yang sesuai
1. Dapatkan persetujuan sponsor untuk melanjutkan


## 6.4 Keluaran
Keluaran Fase A dapat mencakup, tetapi tidak terbatas pada:
1. Pernyataan Pekerjaan Arsitektur yang Disetujui (lihat Bagian IV,Bagian 32.2.20), termasuk khususnya:
* — Deskripsi dan ruang lingkup proyek arsitektur
* — Tinjauan Visi Arsitektur
* — Rencana dan jadwal proyek arsitektur

2. Pernyataan prinsip bisnis, tujuan bisnis, dan pendorong bisnis yang disempurnakan (lihat Bagian IV,Bagian 32.2.9)
3. Prinsip Arsitektur (lihat Bagian IV,Bab 20)
4. Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10)
5. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21) (untuk perikatan), termasuk:
* — Metode arsitektur yang disesuaikan
* — Konten arsitektur yang disesuaikan (kiriman dan artefak)
* — Alat yang dikonfigurasi dan digunakan

6. Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8), termasuk:
* — Deskripsi masalah
* — Tujuan Pernyataan Karya Arsitektur
* — Tampilan ringkasan
* — Skenario Bisnis (opsional)
* — Menyempurnakan persyaratan pemangku kepentingan tingkat tinggi utama

7. Draf Dokumen Definisi Arsitektur, termasuk (bila dalam ruang lingkup):
* — Arsitektur Bisnis Dasar, Versi 0.1
* — Arsitektur Teknologi Dasar, Versi 0.1
* — Arsitektur Data Dasar, Versi 0.1
* — Arsitektur Aplikasi Baseline, Versi 0.1
* — Arsitektur Bisnis Target, Versi 0.1
* — Arsitektur Teknologi Target, Versi 0.1
* — Arsitektur Data Target, Versi 0.1
* — Arsitektur Aplikasi Target, Versi 0.1

8. Rencana Komunikasi (lihat Bagian IV,Bagian 32.2.12)
9. Konten tambahan yang mengisi Repositori Arsitektur (lihat Bagian IV,Bagian 32.2.5)
_* Catatan:Beberapa skenario bisnis dapat digunakan untuk menghasilkan satu Architecture Vision._

Output dapat mencakup beberapa atau semua hal berikut:
1. Matriks:
* — Matriks Peta Pemangku Kepentingan

2. Diagram:
* — Diagram Model Bisnis
* — Peta Kemampuan Bisnis
* — Peta Aliran Nilai
* — Diagram Rantai Nilai
* — Diagram Konsep Solusi


## 6.5 Pendekatan
## 6.5.1 Umum
Fase A dimulai dengan penerimaan Permintaan Karya Arsitektur dari organisasi sponsor ke organisasi arsitektur.

Isu-isu yang terlibat dalam memastikan pengakuan dan dukungan yang tepat dari manajemen perusahaan, serta dukungan dan komitmen manajemen lini, dibahas di Bagian VI,Bagian 44.1.4.

Fase A juga mendefinisikan apa yang ada di dalam dan di luar lingkup upaya arsitektur dan kendala yang harus ditangani. Keputusan pelingkupan perlu dibuat berdasarkan penilaian praktis ketersediaan sumber daya dan kompetensi, dan nilai yang secara realistis dapat diharapkan untuk diperoleh perusahaan dari lingkup pekerjaan arsitektur yang dipilih. Isu-isu yang terlibat dalam hal ini dibahas dalamBagian 4.5. Masalah pelingkupan yang dibahas dalam fase Visi Arsitektur akan dibatasi pada tujuan khusus untuk siklus ADM ini dan akan dibatasi dalam definisi ruang lingkup keseluruhan untuk aktivitas arsitektur sebagaimana ditetapkan dalam Fase Awal dan diwujudkan dalam kerangka arsitektur.

Dalam situasi di mana kerangka kerja arsitektur yang ada tidak sesuai untuk mencapai Visi Arsitektur yang diinginkan, tinjau kembali Tahap Awal dan perluas keseluruhan kerangka kerja arsitektur untuk perusahaan.

Kendala biasanya akan diinformasikan oleh prinsip bisnis dan Prinsip Arsitektur, yang dikembangkan sebagai bagian dari Fase Awal (lihatBab 5).

Biasanya, prinsip bisnis, tujuan bisnis, dan pendorong strategis organisasi sudah ditentukan di tempat lain dalam perusahaan. Jika demikian, kegiatan di Fase A melibatkan memastikan bahwa definisi yang ada saat ini, dan mengklarifikasi area ambiguitas apa pun. Kalau tidak, ini melibatkan pendefinisian barang-barang penting ini untuk pertama kalinya.

Demikian pula, Prinsip-Prinsip Arsitektur yang membentuk bagian dari kendala pada pekerjaan arsitektur biasanya telah didefinisikan pada Tahap Awal (lihatBab 5). Kegiatan di Fase A berkaitan dengan memastikan bahwa definisi prinsip yang ada saat ini, dan mengklarifikasi setiap bidang ambiguitas. Jika tidak, ini memerlukan pendefinisian Prinsip Arsitektur untuk pertama kalinya, seperti yang dijelaskan pada Bagian III,Bab 20.


### 6.5.2 Membuat Visi Arsitektur
Visi Arsitektur memberi sponsor alat utama untuk menjual manfaat dari kemampuan yang diusulkan kepada pemangku kepentingan dan pembuat keputusan dalam perusahaan. Architecture Vision menjelaskan bagaimana kapabilitas baru akan memenuhi tujuan bisnis dan tujuan strategis dan mengatasi masalah pemangku kepentingan saat diimplementasikan.

Integral ke Architecture Vision adalah pemahaman tentang teknologi yang muncul dan potensi dampaknya terhadap industri dan perusahaan, yang tanpanya banyak peluang bisnis yang mungkin terlewatkan.

Mengklarifikasi dan menyepakati tujuan dari upaya arsitektur adalah salah satu bagian kunci dari kegiatan ini, dan tujuan tersebut perlu tercermin secara jelas dalam visi yang dibuat. Proyek arsitektur sering dilakukan dengan tujuan tertentu — serangkaian penggerak bisnis tertentu yang mewakili pengembalian investasi bagi pemangku kepentingan dalam pengembangan arsitektur. Mengklarifikasi tujuan itu, dan mendemonstrasikan bagaimana hal itu akan dicapai oleh pengembangan arsitektur yang diusulkan, adalah inti dari Architecture Vision

Biasanya, elemen kunci dari Architecture Vision — seperti misi, visi, strategi, dan tujuan perusahaan — telah didokumentasikan sebagai bagian dari beberapa strategi bisnis yang lebih luas atau aktivitas perencanaan perusahaan yang memiliki siklus hidupnya sendiri di dalam perusahaan. Dalam kasus seperti itu, aktivitas di Fase A berkaitan dengan memverifikasi dan memahami strategi dan tujuan bisnis yang terdokumentasi, dan mungkin menjembatani antara strategi dan tujuan perusahaan di satu sisi, dan strategi dan tujuan yang tersirat dalam realitas arsitektur saat ini.

Model bisnis adalah artefak strategi utama yang dapat memberikan perspektif seperti itu, dengan menunjukkan bagaimana organisasi bermaksud memberikan nilai kepada pelanggan dan pemangku kepentingannya.Bagian 6.3.4memperkenalkan penerapan model bisnis sebagai langkah dalam mengembangkan Architecture Vision.

Dalam kasus lain, sedikit atau tidak ada pekerjaan Arsitektur Bisnis yang mungkin telah dilakukan hingga saat ini. Dalam kasus seperti itu, akan ada kebutuhan bagi tim arsitektur untuk meneliti, memverifikasi, dan mendapatkan dukungan untuk tujuan dan proses bisnis utama yang didukung oleh arsitektur. Ini dapat dilakukan sebagai latihan berdiri bebas, baik sebelum pengembangan arsitektur, atau sebagai bagian dari fase inisiasi ADM (Tahap Pendahuluan).

Latihan ini harus memeriksa dan mencari materi yang ada pada konsep dasar Arsitektur Bisnis seperti:
1. **Kemampuan Bisnis** , yang mewakili kemampuan atau kapasitas tertentu yang mungkin dimiliki atau ditukar oleh bisnis untuk mencapai tujuan atau hasil tertentu

Pada fase ini, arsitek harus menentukan apakah ada kerangka kerja dalam organisasi untuk mewakili kemampuan bisnis. Jika tidak ada, arsitek harus mempertimbangkan apakah mengembangkan kerangka kerja berada dalam lingkup proyek. Untuk pengenalan kapabilitas bisnis, lihat The Open Group Guide to Business Capabilities.

1. **Aliran Nilai** , yang mewakili kumpulan aktivitas penambahan nilai ujung ke ujung yang menciptakan hasil keseluruhan untuk pelanggan, pemangku kepentingan, atau pengguna akhir

Untuk pengantar value stream, lihat TOGAF®Panduan Serial: Value Streams.

1. **Peta Organisasi** , yang menggambarkan hubungan antara entitas utama yang membentuk perusahaan, mitranya, dan pemangku kepentingan

Karena bagan organisasi tradisional seringkali tidak memiliki detail yang diperlukan untuk mencerminkan cakupan penuh aktivitas perusahaan, arsitek dapat membantu mengidentifikasi dan memahami jaringan hubungan yang kompleks antara entitas bisnis serta di mana kapabilitas bisnis digunakan dan koneksi ke tahap aliran nilai. Ini disempurnakan dan diperluas dalam fase berikutnya.

Selain itu, Architecture Vision mengeksplorasi domain lain yang sesuai untuk Enterprise Architecture yang ada. Domain-domain ini dapat mencakup elemen-elemen dari domain dasar, namun melayani tujuan tambahan bagi para pemangku kepentingan. Contoh domain dapat mencakup:
* Informasi
* Keamanan
* Digital
* Manajemen Jaringan
* Pengetahuan
* Khusus industri
* Jasa
* Kemitraan
* Keamanan cyber

Domain-domain ini dapat berdiri sendiri atau terhubung dengan domain lain untuk memberikan pandangan visi dan struktur organisasi di seluruh perusahaan

Fase Architecture Vision mencakup pelaksanaan penilaian bisnis (menggunakan, misalnya, skenario bisnis) di mana faktor-faktor kritis didokumentasikan dan berbagai tindakan dinilai. Keuntungan dan kerugian tingkat tinggi, termasuk risiko dan peluang, didokumentasikan dan tindakan terbaik dipilih untuk menjadi dasar Visi Arsitektur.

Architecture Vision memberikan gambaran tingkat tinggi dari Baseline dan Target Architectures, yang mencakup domain bisnis, data, aplikasi, dan teknologi. Deskripsi garis besar ini dikembangkan dalam fase berikutnya

Setelah Visi Arsitektur didefinisikan dan didokumentasikan dalam Pernyataan Pekerjaan Arsitektur, sangat penting untuk menggunakannya untuk membangun konsensus, seperti yang dijelaskan dalam Bagian VI,Bagian 44.1.4. Tanpa konsensus ini sangat tidak mungkin arsitektur final akan diterima oleh organisasi secara keseluruhan. Konsensus diwakili oleh organisasi sponsor yang menandatangani Pernyataan Karya Arsitektur

# Bab 7
# Fase B: Arsitektur Bisnis

Bab ini menjelaskan tentang pengembangan Arsitektur Bisnis untuk mendukung Visi Arsitektur yang disepakati.
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/e4fc7f0c-af34-4d5c-adc1-ad28e2c125af)

## 7.1 Tujuan
Tujuan Fase B adalah untuk:
* Kembangkan Arsitektur Bisnis Sasaran yang menjelaskan bagaimana perusahaan perlu beroperasi untuk mencapai tujuan bisnis, dan menanggapi penggerak strategis yang ditetapkan dalam Visi Arsitektur, dengan cara yang membahas Pernyataan Kerja Arsitektur dan perhatian pemangku kepentingan
* Identifikasi calon komponen Roadmap Arsitektur berdasarkan kesenjangan antara Baseline dan Target Arsitektur Bisnis

## 7.2 Masukan
Bagian ini mendefinisikan input ke Fase B.

### 7.2.1 Bahan Referensi di Luar Perusahaan
* Bahan referensi arsitektur (lihat Bagian IV,Bagian 32.2.5)

### 7.2.2 Input Non-Arsitektural
* Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17)
* Prinsip bisnis, tujuan bisnis, dan pendorong bisnis (lihat Bagian IV,Bagian 32.2.9)
* Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10)
* Rencana Komunikasi (lihat Bagian IV,Bagian 32.2.12)

### 7.2.3 Input Arsitektur
1. Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk: 
* Lingkup organisasi yang terkena dampak
* Penilaian kematangan, kesenjangan, dan pendekatan resolusi
* Peran dan tanggung jawab untuk tim arsitektur
* Kendala pada pekerjaan arsitektur
* Kebutuhan anggaran
* Strategi tata kelola dan dukungan

2. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
* Metode arsitektur yang disesuaikan
* Konten arsitektur yang disesuaikan (kiriman dan artefak)
* Alat yang dikonfigurasi dan digunakan

3. Pernyataan Pekerjaan Arsitektur yang Disetujui (lihat Bagian IV,Bagian 32.2.20)
4. Prinsip Arsitektur (lihat Bagian IV,Bagian 32.2.4), termasuk prinsip bisnis, jika sudah ada sebelumnya
5. Rangkaian Perusahaan (lihat Bagian V,Bab 35)

6. Repositori Arsitektur (lihat Bagian IV,Bagian 32.2.5), termasuk:
* Blok bangunan yang dapat digunakan kembali
* Model referensi yang tersedia untuk umum
* Model referensi khusus organisasi
* Standar organisasi

7. Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8), termasuk:
* Deskripsi masalah
* Tujuan Pernyataan Karya Arsitektur
* Tampilan ringkasan
* Skenario Bisnis (opsional)
* Menyempurnakan persyaratan pemangku kepentingan tingkat tinggi utama

8. Draf Dokumen Definisi Arsitektur, termasuk (bila dalam ruang lingkup):
* Arsitektur Bisnis Dasar, Versi 0.1
* Arsitektur Teknologi Dasar, Versi 0.1
* Arsitektur Data Dasar, Versi 0.1
* Arsitektur Aplikasi Baseline, Versi 0.1
* Arsitektur Bisnis Target, Versi 0.1
* Arsitektur Teknologi Target, Versi 0.1
* Arsitektur Data Target, Versi 0.1
* Arsitektur Aplikasi Target, Versi 0.1

## 7.3 Langkah

Tingkat detail yang dibahas dalam Fase B akan bergantung pada ruang lingkup dan tujuan dari upaya arsitektur secara keseluruhan.

Model-model baru yang mencirikan kebutuhan bisnis perlu didefinisikan secara rinci selama Fase B. Artefak bisnis yang ada untuk dibawa dan didukung di lingkungan target mungkin sudah cukup ditentukan dalam pekerjaan arsitektur sebelumnya; tetapi, jika tidak, mereka juga perlu ditentukan di Fase B.

Urutan langkah-langkah dalam Fase B serta waktu dimulai dan diselesaikan secara formal harus disesuaikan dengan situasi yang ada, sesuai dengan Tata Kelola Arsitektur yang ditetapkan. Secara khusus, tentukan apakah dalam situasi ini tepat untuk melakukan pengembangan Baseline atau Target Architecture terlebih dahulu, seperti yang dijelaskan pada Bagian III,Bab 18.

Semua aktivitas yang telah dimulai dalam langkah-langkah ini harus ditutup selama langkah Finalisasi Arsitektur Bisnis (lihatBagian 7.3.8). Dokumentasi yang dihasilkan dari langkah-langkah ini harus dipublikasikan secara formal dalam langkah Buat Dokumen Definisi Arsitektur (lihatBagian 7.3.9).

Langkah-langkah dalam Fase B adalah sebagai berikut:
* Pilih model referensi, sudut pandang, dan alat (lihat Bagian 7.3.1)
* Mengembangkan Deskripsi Arsitektur Bisnis Baseline (lihat Bagian 7.3.2)
* Mengembangkan Deskripsi Arsitektur Bisnis Sasaran (lihat Bagian 7.3.3)
* Lakukan analisis kesenjangan (lihat Bagian 7.3.4)
* Tentukan kandidat komponen roadmap (lihat Bagian 7.3.5)
* Selesaikan dampak di Lanskap Arsitektur (lihat Bagian 7.3.6)
* Lakukan tinjauan pemangku kepentingan formal (lihat Bagian 7.3.7)
* Finalisasi Arsitektur Bisnis (lihat Bagian 7.3.8)
* Buat Dokumen Definisi Arsitektur (lihatBagian 7.3.9)

### 7.3.1 Memilih Model Referensi, Sudut Pandang, dan Alat
Pilih sumber daya Arsitektur Bisnis yang relevan (model referensi, pola, dll.) dari Repositori Arsitektur, berdasarkan penggerak bisnis, serta pemangku kepentingan dan kepentingan.

Pilih sudut pandang Arsitektur Bisnis yang relevan (misalnya, operasi, manajemen, keuangan); yaitu, hal-hal yang akan memungkinkan arsitek menunjukkan bagaimana perhatian pemangku kepentingan ditangani dalam Arsitektur Bisnis.

Identifikasi alat dan teknik yang sesuai untuk digunakan untuk pengambilan, pemodelan, dan analisis, terkait dengan sudut pandang yang dipilih. Bergantung pada tingkat kecanggihan yang dijamin, ini dapat terdiri dari dokumen atau spreadsheet sederhana, atau alat dan teknik pemodelan yang lebih canggih, seperti model aktivitas, model proses bisnis, model kasus penggunaan, dll.

#### 7.3.1.1 Menentukan Keseluruhan Proses Pemodelan
Pemodelan bisnis dan penilaian strategi adalah teknik yang efektif untuk membingkai status target Arsitektur Bisnis organisasi (lihatBagian 6.3.4). Keluaran dari aktivitas tersebut kemudian digunakan untuk mengartikulasikan kemampuan bisnis, struktur organisasi, dan aliran nilai yang diperlukan untuk menutup kesenjangan antara kondisi saat ini dan target. Seperti yang dibahas diBagian 6.5, kerangka kerja untuk peta ini mungkin sudah ada dan harus dimanfaatkan, sekarang menggunakannya untuk mengkarakterisasi kesenjangan dan pemetaan nilai bisnis yang lebih baik untuk mencapai Target Arsitektur Bisnis.

Untuk setiap sudut pandang, pilih model yang diperlukan untuk mendukung tampilan spesifik yang diperlukan, dengan menggunakan alat atau metode yang dipilih.

Pastikan bahwa semua kekhawatiran pemangku kepentingan tercakup. Jika tidak, buat model baru untuk mengatasi masalah yang tidak tercakup, atau tingkatkan model yang ada (lihatBagian 7.5.6). Skenario bisnis adalah teknik yang berguna untuk menemukan dan mendokumentasikan persyaratan bisnis, dan dapat digunakan secara iteratif, pada berbagai tingkat detail dalam dekomposisi hirarkis Arsitektur Bisnis. Skenario bisnis dijelaskan dalam TOGAF®Panduan Seri: Skenario Bisnis.

Teknik yang dijelaskan diBagian 7.5dapat digunakan untuk semakin membusuk bisnis:
* **Pemetaan Kemampuan Bisnis**: mengidentifikasi, mengkategorikan, dan menguraikan kapabilitas bisnis yang diperlukan agar bisnis memiliki kemampuan untuk memberikan nilai kepada satu atau lebih pemangku kepentingan
* **Pemetaan Organisasi**:representasi dari struktur organisasi bisnis (termasuk domain pihak ketiga), yang menggambarkan unit bisnis, dekomposisi unit tersebut menjadi fungsi tingkat rendah, dan hubungan organisasi (unit ke unit dan pemetaan ke kemampuan bisnis, lokasi, dan atribut lainnya)
* **Pemetaan Aliran Nilai**: perincian aktivitas yang dilakukan organisasi untuk menciptakan nilai yang dipertukarkan dengan pemangku kepentingan, 
Peta aliran nilai menggambarkan bagaimana sebuah organisasi memberikan nilai dan berada dalam konteks kumpulan pemangku kepentingan tertentu, dan meningkatkan kemampuan bisnis untuk menciptakan nilai pemangku kepentingan dan menyelaraskan dengan aspek lain dari Arsitektur Bisnis Target.
* **Analisis Terstruktur**: mengidentifikasi fungsi bisnis utama dalam lingkup arsitektur, dan memetakan fungsi tersebut ke unit organisasi dalam bisnis
* **Analisis kasus penggunaan**: perincian fungsi tingkat bisnis lintas pelaku dan organisasi memungkinkan pelaku dalam suatu fungsi untuk diidentifikasi dan memungkinkan perincian ke dalam layanan yang mendukung/menyampaikan kemampuan fungsional tersebut
* **Pemodelan Proses**: perincian fungsi atau layanan bisnis melalui pemodelan proses memungkinkan elemen-elemen proses diidentifikasi, dan memungkinkan identifikasi layanan atau fungsi bisnis tingkat rendah

Tingkat dan ketelitian dekomposisi yang diperlukan bervariasi dari satu perusahaan ke perusahaan lainnya, serta di dalam perusahaan, dan arsitek harus mempertimbangkan tujuan, sasaran, ruang lingkup, dan tujuan perusahaan dari upaya Arsitektur Perusahaan untuk menentukan tingkat dekomposisi.

#### 7.3.1.2 Mengidentifikasi Tingkat Perincian Layanan yang Diperlukan, Batasan, dan Kontrak
Kerangka konten TOGAF membedakan antara fungsi bisnis dan layanan bisnis. Layanan bisnis adalah fungsi spesifik yang memiliki batasan yang jelas dan jelas yang diatur secara eksplisit. Untuk memungkinkan fleksibilitas arsitek untuk menentukan layanan bisnis pada tingkat perincian yang sesuai untuk dan dapat dikelola oleh bisnis, fungsi dibagi sebagai berikut: fungsi tingkat mikro akan memiliki batasan yang jelas dan terdefinisi, tetapi mungkin tidak diatur secara eksplisit . Demikian pula, fungsi bisnis makro dapat diatur secara eksplisit, tetapi mungkin tidak memiliki batasan yang jelas dan jelas

Oleh karena itu, fase Arsitektur Bisnis perlu mengidentifikasi komponen arsitektur mana yang merupakan fungsi dan mana yang merupakan layanan. Layanan dibedakan dari fungsi melalui definisi eksplisit dari kontrak layanan. Ketika Arsitektur Baseline sedang dikembangkan, mungkin kontrak eksplisit tidak ada dan oleh karena itu akan menjadi kebijaksanaan arsitek untuk menentukan apakah ada manfaat dalam mengembangkan kontrak tersebut sebelum memeriksa Arsitektur Target apa pun.

Kontrak layanan mencakup antarmuka bisnis/fungsional dan juga antarmuka teknologi/data. Arsitektur Bisnis akan menentukan kontrak layanan di tingkat bisnis/fungsional, yang akan diperluas dalam fase Arsitektur Aplikasi dan Teknologi.

Perincian layanan bisnis harus ditentukan sesuai dengan pendorong bisnis, sasaran, sasaran, dan ukuran untuk area bisnis ini. Layanan berbutir halus memungkinkan pengelolaan dan pengukuran yang lebih dekat (dan dapat digabungkan untuk menciptakan layanan berbutir kasar), tetapi memerlukan upaya yang lebih besar untuk mengaturnya. Pedoman untuk identifikasi layanan dan definisi mereka kontrak dapat ditemukan di TOGAF®Panduan Seri: Menggunakan TOGAF®Kerangka untuk Mendefinisikan dan Mengatur Arsitektur Berorientasi Layanan.

#### 7.3.1.3 Mengidentifikasi Katalog Blok Bangunan Bisnis yang Diperlukan

Katalog menangkap inventaris aset inti bisnis. Katalog bersifat hierarkis dan menangkap dekomposisi blok bangunan dan juga dekomposisi di seluruh blok bangunan terkait (misalnya, organisasi/aktor).
Katalog membentuk bahan mentah untuk pengembangan matriks dan tampilan dan juga bertindak sebagai sumber daya utama untuk mengelola bisnis dan kapabilitas TI.

Katalog berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Bisnis:
* Katalog Aliran Nilai
* Katalog Kemampuan Bisnis
* Katalog Tahapan Value Stream
* Katalog Organisasi/Aktor
* Katalog Penggerak/Tujuan/Tujuan
* Katalog peran
* Katalog Layanan Bisnis/Fungsi
* Katalog lokasi
* Katalog Proses/Peristiwa/Kontrol/Produk
* Katalog Kontrak/Ukuran
Struktur katalog didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

#### 7.3.1.4 Mengidentifikasi Matriks yang Diperlukan
Matriks menunjukkan hubungan inti antara entitas model terkait.
Matriks membentuk bahan mentah untuk pengembangan pandangan dan juga bertindak sebagai sumber utama untuk penilaian dampak, yang dilakukan sebagai bagian dari analisis kesenjangan.

Matriks berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Bisnis:
* Matriks Aliran Nilai/Kemampuan (menampilkan kemampuan yang diperlukan untuk mendukung setiap tahap aliran nilai)
* Matriks Strategi/Kemampuan (menampilkan kemampuan yang diperlukan untuk mendukung pernyataan strategi tertentu)
* Matriks Kapabilitas/Organisasi (menampilkan elemen organisasi yang mengimplementasikan setiap kapabilitas)
* Matriks Interaksi Bisnis (menunjukkan ketergantungan dan komunikasi antara organisasi dan aktor)
* Matriks Aktor/Peran (menunjukkan peran yang dilakukan oleh masing-masing aktor)

Struktur matriks didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

7.3.1.5 Identifikasi Diagram yang Diperlukan
Diagram menyajikan informasi Arsitektur Bisnis dari sekumpulan perspektif (sudut pandang) yang berbeda sesuai dengan kebutuhan pemangku kepentingan.

Diagram berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Bisnis:
* Diagram Model Bisnis
* Peta Kemampuan Bisnis
* Peta Aliran Nilai
* Peta Organisasi
* Diagram Jejak Bisnis
* Diagram Layanan/Informasi Bisnis
* Diagram Dekomposisi Fungsional
* Diagram Sasaran/Tujuan/Layanan
* Diagram Kasus Penggunaan Bisnis
* Diagram Dekomposisi Organisasi
* Diagram Alur Proses
* Diagram peristiwa

Struktur diagram didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

#### 7.3.1.6 Mengidentifikasi Jenis Persyaratan yang Dikumpulkan
Setelah katalog, matriks, dan diagram Arsitektur Bisnis telah dikembangkan, pemodelan arsitektur diselesaikan dengan memformalkan persyaratan yang berfokus pada bisnis untuk mengimplementasikan Arsitektur Target.

Persyaratan ini mungkin:
* Berkaitan dengan domain bisnis
* Memberikan input persyaratan ke Arsitektur Data, Aplikasi, dan Teknologi
* Berikan panduan terperinci untuk direfleksikan selama desain dan implementasi untuk memastikan bahwa solusi memenuhi persyaratan arsitektur asli

Dalam langkah ini, arsitek harus mengidentifikasi persyaratan yang harus dipenuhi oleh arsitektur (lihatBagian 16.5.2).

Dalam banyak kasus, Definisi Arsitektur tidak dimaksudkan untuk memberikan persyaratan terperinci atau komprehensif untuk suatu solusi (karena ini dapat ditangani dengan lebih baik melalui disiplin manajemen persyaratan umum). Cakupan konten persyaratan yang diharapkan harus ditetapkan selama fase Visi Arsitektur dan didokumentasikan dalam Pernyataan Pekerjaan Arsitektur yang disetujui.

Setiap persyaratan, atau perubahan persyaratan, yang berada di luar ruang lingkup yang ditentukan dalam Pernyataan Karya Arsitektur harus diserahkan ke Repositori Persyaratan untuk dikelola melalui proses Manajemen Persyaratan yang diatur.

### 7.3.2 Mengembangkan Deskripsi Arsitektur Bisnis Baseline
Mengembangkan Deskripsi Dasar dari Arsitektur Bisnis yang ada, sejauh yang diperlukan untuk mendukung Arsitektur Bisnis Sasaran. Ruang lingkup dan tingkat detail yang akan didefinisikan akan tergantung pada sejauh mana elemen bisnis yang ada kemungkinan akan dibawa ke dalam Arsitektur Bisnis Target, dan pada apakah Deskripsi Arsitektur ada, seperti yang dijelaskan dalamBagian 7.5. Sedapat mungkin, identifikasi blok bangunan Arsitektur Bisnis yang relevan, dengan menggambar di Architecture Repository (lihat Bagian V,Bab 37).

Jika model arsitektur baru perlu dikembangkan untuk memenuhi kepentingan pemangku kepentingan, gunakan model yang diidentifikasi dalam Langkah 1 sebagai panduan untuk membuat konten arsitektur baru untuk menjelaskan Arsitektur Baseline.

### 7.3.3 Mengembangkan Deskripsi Arsitektur Bisnis Sasaran
Kembangkan Deskripsi Target untuk Arsitektur Bisnis, sejauh yang diperlukan untuk mendukung Visi Arsitektur. Cakupan dan tingkat detail yang akan ditentukan akan bergantung pada relevansi elemen bisnis untuk mencapai Visi Arsitektur Target, dan pada apakah ada deskripsi arsitektur. Sedapat mungkin, identifikasi blok bangunan Arsitektur Bisnis yang relevan, dengan menggambar di Architecture Repository (lihat Bagian V,Bab 37).

Jika model arsitektur baru perlu dikembangkan untuk memenuhi perhatian pemangku kepentingan, gunakan model yang diidentifikasi dalam Langkah 1 sebagai panduan untuk membuat konten arsitektur baru untuk menjelaskan Arsitektur Target.

### 7.3.4 Melakukan Analisis Kesenjangan
Verifikasi model arsitektur untuk konsistensi dan akurasi internal:
* Lakukan analisis trade-off untuk menyelesaikan konflik (jika ada) di antara pandangan yang berbeda
* Validasi bahwa model mendukung prinsip, tujuan, dan kendala
* Catat perubahan pada sudut pandang yang direpresentasikan dalam model yang dipilih dari Repositori Arsitektur, dan dokumen
* Uji model arsitektur untuk kelengkapan terhadap persyaratan

Identifikasi kesenjangan antara garis dasar dan target, dengan menggunakan teknik analisis kesenjangan seperti yang dijelaskan pada Bagian III,Bab 23.

### 7.3.5 Mendefinisikan Kandidat Roadmap Komponen
Menyusul pembuatan Baseline Architecture, Target Architecture, dan hasil gap analysis, business roadmap diperlukan untuk memprioritaskan aktivitas pada fase mendatang.

Peta Jalan Arsitektur Bisnis awal ini akan digunakan sebagai bahan baku untuk mendukung definisi yang lebih terperinci dari peta jalan lintas disiplin yang terkonsolidasi dalam fase Peluang & Solusi.

7.3.6 Menyelesaikan Dampak di Lanskap Arsitektur
Setelah Arsitektur Bisnis selesai, perlu untuk memahami dampak atau implikasi yang lebih luas.
Pada tahap ini, artefak arsitektur lain dalam Lanskap Arsitektur harus diperiksa untuk mengidentifikasi:
* Apakah Arsitektur Bisnis ini berdampak pada arsitektur yang sudah ada sebelumnya?
* Apakah perubahan terbaru telah dilakukan yang berdampak pada Arsitektur Bisnis?
* Apakah ada peluang untuk memanfaatkan pekerjaan dari Arsitektur Bisnis ini di area lain dalam organisasi?
* Apakah Arsitektur Bisnis ini memengaruhi proyek lain (termasuk yang direncanakan maupun yang sedang berjalan)?
* Apakah Arsitektur Bisnis ini akan terpengaruh oleh proyek lain (termasuk yang direncanakan maupun yang sedang berjalan)?

### 7.3.7 Melakukan Tinjauan Pemangku Kepentingan Formal
Periksa motivasi asli untuk proyek arsitektur dan Pernyataan Pekerjaan Arsitektur terhadap Arsitektur Bisnis yang diusulkan, tanyakan apakah cocok untuk tujuan mendukung pekerjaan selanjutnya di domain arsitektur lainnya. Perbaiki Arsitektur Bisnis yang diusulkan hanya jika diperlukan.

### 7.3.8 Finalisasi Arsitektur Bisnis
* Pilih standar untuk setiap blok penyusun, gunakan kembali sebanyak mungkin dari model referensi yang dipilih dari Repositori Arsitektur
* Sepenuhnya mendokumentasikan setiap blok bangunan
* Melakukan pemeriksaan silang akhir dari keseluruhan arsitektur terhadap tujuan bisnis; mendokumentasikan alasan untuk keputusan blok bangunan dalam dokumen arsitektur
* Mendokumentasikan laporan ketertelusuran persyaratan akhir
* Dokumentasikan pemetaan akhir arsitektur dalam Architecture Repository; dari blok bangunan yang dipilih, identifikasi yang mungkin digunakan kembali (praktik kerja, peran, hubungan bisnis, deskripsi pekerjaan, dll.), dan publikasikan melalui Repositori Arsitektur
* Finalisasi semua produk kerja, seperti hasil gap analysis

### 7.3.9 Membuat Dokumen Definisi Arsitektur
1. Dokumentasikan alasan untuk membuat keputusan blok dalam Dokumen Definisi Arsitektur
2. Persiapkan bagian bisnis dari Dokumen Definisi Arsitektur, yang terdiri dari beberapa atau semua:
* Jejak bisnis (deskripsi tingkat tinggi tentang orang dan lokasi yang terlibat dengan fungsi bisnis utama)
* Penjelasan rinci tentang fungsi bisnis dan kebutuhan informasinya
* Jejak manajemen (menunjukkan rentang kendali dan akuntabilitas)
* Standar, aturan, dan pedoman yang menunjukkan praktik kerja, undang-undang, ukuran keuangan, dll.
* Matriks keterampilan dan serangkaian deskripsi pekerjaan

Jika sesuai, gunakan laporan dan/atau grafik yang dihasilkan oleh alat pemodelan untuk mendemonstrasikan tampilan utama arsitektur. Rutekan dokumen untuk ditinjau oleh pemangku kepentingan terkait, dan gabungkan umpan balik.

## 7.4 Keluaran
Keluaran Fase B dapat mencakup, namun tidak terbatas pada:

1. Versi penyampaian fase Architecture Vision yang disempurnakan dan diperbarui, jika berlaku, termasuk:
* Pernyataan Karya Arsitektur (lihat Bagian IV,Bagian 32.2.20), diperbarui jika perlu
* Prinsip bisnis yang divalidasi, tujuan bisnis, dan pendorong bisnis (lihat Bagian IV,Bagian 32.2.9), diperbarui jika perlu
* Prinsip Arsitektur (lihat Bagian IV,Bagian 32.2.4)

2. Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk:
* Arsitektur Bisnis Dasar, Versi 1.0 (terperinci), jika sesuai
* Target Arsitektur Bisnis, Versi 1.0 (detail), termasuk:
> 1. Struktur organisasi
> 1. mengidentifikasi lokasi bisnis dan menghubungkannya dengan unit organisasi
> 1. Tujuan dan sasaran bisnis 
> 1. untuk perusahaan dan setiap unit organisasi
> 1. Fungsi bisnis 
> 1. langkah terperinci dan rekursif yang melibatkan dekomposisi berturut-turut dari area fungsional utama menjadi sub-fungsi
> 1. Layanan bisnis
> 1. layanan yang diberikan perusahaan dan setiap unit perusahaan kepada pelanggannya, baik secara internal maupun eksternal
> 1. Proses bisnis, termasuk pengukuran dan penyampaian
> 1. Peran bisnis, termasuk pengembangan dan modifikasi persyaratan keterampilan 
> 1. Model data bisnis
> 1. Korelasi organisasi dan fungsi — menghubungkan fungsi bisnis ke unit organisasi dalam bentuk laporan matriks

* Tampilan yang sesuai dengan sudut pandang yang dipilih yang menangani masalah pemangku kepentingan utama

3. Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6, di halaman 354), termasuk persyaratan Arsitektur Bisnis seperti:
* Hasil analisis kesenjangan
* Persyaratan teknis — mengidentifikasi, mengkategorikan, dan memprioritaskan implikasi untuk bekerja di domain arsitektur yang tersisa; misalnya, dengan matriks ketergantungan/prioritas (misalnya, membimbing trade-off antara kecepatan pemrosesan transaksi dan keamanan); daftar model spesifik yang diharapkan diproduksi (misalnya, dinyatakan sebagai primitif dari Zachman Framework)

4. Persyaratan bisnis yang diperbarui
5. Komponen Arsitektur Bisnis dari Roadmap Arsitektur (lihat Bagian IV,Bagian 32.2.7) 
Keluaran dapat mencakup beberapa atau semua hal berikut:

6. Katalog:
* — Katalog Value Stream
* — Katalog Kemampuan Bisnis
* — Katalog Tahapan Value Stream
* — Katalog Organisasi/Aktor
* — Katalog Penggerak/Tujuan/Tujuan
* — Katalog peran
* — Katalog Layanan/Fungsi Bisnis
* — Katalog lokasi
* — Katalog Proses/Peristiwa/Kontrol/Produk
* — Katalog Kontrak/Ukuran

7. Matriks:
* — Matriks Aliran Nilai/Kemampuan
* — Matriks Strategi/Kemampuan
* — Matriks Kemampuan/Organisasi
* — Matriks Interaksi Bisnis
* — Matriks Aktor/Peran

8. Diagram:
* — Diagram Model Bisnis
* — Peta Kemampuan Bisnis
* — Peta Aliran Nilai
* — Peta Organisasi
* — Diagram Jejak Bisnis
* — Diagram Layanan/Informasi Bisnis
* — Diagram Dekomposisi Fungsional
* — Diagram Siklus Hidup Produk
* — Diagram Sasaran/Tujuan/Layanan
* — Diagram Kasus Penggunaan Bisnis
* — Diagram Dekomposisi Organisasi
* — Diagram Alir Proses
* — Diagram peristiwa

## 7.5 Pendekatan
Arsitektur Bisnis adalah representasi holistik, pandangan bisnis multi-dimensi dari: kemampuan, pengiriman nilai end-to-end, informasi, dan struktur organisasi; dan hubungan antara pandangan bisnis dan strategi, produk, kebijakan, inisiatif, dan pemangku kepentingan.

Arsitektur Bisnis menghubungkan elemen bisnis dengan tujuan bisnis dan elemen domain lainnya.

### 7.5.1 Umum
Pengetahuan tentang Arsitektur Bisnis adalah prasyarat untuk pekerjaan arsitektur di domain lain (Data, Aplikasi, Teknologi), dan oleh karena itu merupakan aktivitas arsitektur pertama yang perlu dilakukan, jika belum dipenuhi dalam proses organisasi lainnya (perencanaan perusahaan, perencanaan bisnis strategis, rekayasa ulang proses bisnis, dll.).

Dalam istilah praktis, Arsitektur Bisnis juga sering diperlukan sebagai sarana untuk mendemonstrasikan nilai bisnis dari pekerjaan arsitektur selanjutnya kepada pemangku kepentingan utama, dan pengembalian investasi kepada pemangku kepentingan tersebut dari mendukung dan berpartisipasi dalam pekerjaan selanjutnya.

Ruang lingkup pekerjaan di Tahap B terutama ditentukan oleh Visi Arsitektur sebagaimana ditetapkan di Tahap A. Strategi bisnis menentukan tujuan dan pendorong serta metrik untuk sukses, tetapi belum tentu bagaimana cara mencapainya. Itulah peran Arsitektur Bisnis, yang didefinisikan secara rinci di Fase B.

Ini akan sangat tergantung pada lingkungan perusahaan. Dalam beberapa kasus, elemen kunci dari Arsitektur Bisnis dapat dilakukan dalam aktivitas lain; misalnya, misi perusahaan, visi, strategi, dan tujuan dapat didokumentasikan sebagai bagian dari beberapa strategi bisnis yang lebih luas atau kegiatan perencanaan perusahaan yang memiliki siklus hidupnya sendiri di dalam perusahaan.

Dalam kasus seperti itu, mungkin ada kebutuhan untuk memverifikasi dan memperbarui strategi dan rencana bisnis yang saat ini didokumentasikan, dan/atau untuk menjembatani antara penggerak bisnis tingkat tinggi, strategi bisnis, dan sasaran di satu sisi, dan persyaratan bisnis spesifik yang relevan dengan upaya pengembangan arsitektur ini. Strategi bisnis biasanya menentukan apa yang harus dicapai — tujuan dan pendorong, dan metrik untuk sukses — tetapi bukan bagaimana cara mencapainya. Itulah peran Arsitektur Bisnis.

Dalam kasus lain, sedikit atau tidak ada pekerjaan Arsitektur Bisnis yang mungkin telah dilakukan hingga saat ini. Dalam kasus seperti itu, akan ada kebutuhan bagi tim arsitektur untuk meneliti, memverifikasi, dan mendapatkan dukungan untuk tujuan dan proses bisnis utama yang didukung oleh arsitektur. Ini dapat dilakukan sebagai latihan berdiri bebas, baik sebelum pengembangan arsitektur, atau sebagai bagian dari Fase A.
Dalam kedua kasus ini, teknik skenario bisnis (lihat TOGAF®Panduan Seri: Skenario Bisnis), atau metode lain yang menjelaskan persyaratan bisnis utama dan menunjukkan persyaratan teknis tersirat untuk arsitektur TI, dapat digunakan.

Tujuan utamanya adalah menggunakan kembali materi yang ada sebanyak mungkin. Di lingkungan yang lebih matang secara arsitektur, akan ada Definisi Arsitektur yang ada, yang (semoga) akan dipertahankan sejak siklus pengembangan arsitektur terakhir. Jika ada Deskripsi Arsitektur, ini dapat digunakan sebagai titik awal, dan diverifikasi serta diperbarui jika perlu; lihat Bagian V,Bagian 35.4.1.

Kumpulkan dan analisis hanya informasi yang memungkinkan dibuatnya keputusan berdasarkan informasi yang relevan dengan ruang lingkup upaya arsitektur ini. Jika upaya ini difokuskan pada definisi proses bisnis (kemungkinan baru), maka Fase B akan melibatkan banyak pekerjaan yang mendetail. Jika fokus lebih pada Arsitektur Target di domain lain (data/informasi, sistem aplikasi, infrastruktur) untuk mendukung Arsitektur Bisnis yang sudah ada secara esensial, maka penting untuk membangun gambaran lengkap di Fase B tanpa masuk ke detail yang tidak perlu.

### 7.5.2 Mengembangkan Deskripsi Baseline
Jika suatu perusahaan memiliki Deskripsi Arsitektur yang sudah ada, mereka harus digunakan sebagai dasar untuk Deskripsi Baseline. Masukan ini mungkin telah digunakan di Fase A dalam mengembangkan Visi Arsitektur, seperti peta kapabilitas bisnis atau rangkaian nilai inti seperti yang diperkenalkan diBagian 6.5.2, dan mungkin cukup untuk baseline ini.

Alasan untuk memperbarui materi ini termasuk kehilangan kemampuan bisnis, aliran nilai baru, atau mengubah unit organisasi yang sebelumnya tidak dinilai dalam lingkup proyek Arsitektur Perusahaan.Bagian 7.5.3keBagian 7.5.5mengatasi penggunaan metode Arsitektur Bisnis inti untuk memodelkan Arsitektur Bisnis yang didorong oleh ruang lingkup strategi dari Fase A. Perhatikan bahwa menerapkan metode ini untuk mendorong fokus dan status target untuk pekerjaan arsitektur selanjutnya tidak berarti kerangka dasar dari Fase A, seperti peta kapabilitas bisnis perusahaan umum, perlu diubah tetapi diterapkan dengan cara yang didorong oleh ruang lingkup dan kebutuhan proyek Arsitektur Perusahaan tertentu.

Jika tidak ada Deskripsi Arsitektur, informasi harus dikumpulkan dan model Arsitektur Bisnis dikembangkan.

Apa pun ruang lingkup proyek tertentu, penting untuk menentukan apakah pandangan mendasar dari bisnis yang berubah atau penggunaan pandangan tersebut untuk menentukan ruang lingkup, prioritas, dan hubungan untuk proyek tertentu dalam kaitannya dengan sisa proyek. perusahaan

### 7.5.3 Menerapkan Kemampuan Bisnis
Peta kapabilitas bisnis yang ditemukan atau dikembangkan dalam fase Architecture Vision memberikan pandangan mandiri tentang bisnis yang independen dari struktur organisasi saat ini, proses bisnis, sistem dan aplikasi informasi, dan portofolio produk atau layanan lainnya. Kemampuan bisnis tersebut harus dipetakan kembali ke unit organisasi, aliran nilai, sistem informasi, dan rencana strategis dalam lingkup proyek Arsitektur Perusahaan. Pemetaan hubungan ini memberikan wawasan yang lebih luas tentang penyelarasan dan pengoptimalan masing-masing domain tersebut (lihat Pemetaan Hubungan dalam Panduan Grup Terbuka untuk Kemampuan Bisnis).

Teknik analisis umum lainnya melibatkan pemetaan panas, yang dapat digunakan untuk menunjukkan rentang perspektif yang berbeda pada rangkaian kemampuan bisnis inti yang sama. Ini termasuk kematangan, keefektifan, kinerja, dan nilai atau biaya dari setiap kemampuan untuk bisnis. Atribut yang berbeda menentukan warna setiap kapabilitas pada peta kapabilitas bisnis (lihat Heat Mapping di The Open Group Guide to Business Capabilities).

Misalnya, peta panas kematangan kapabilitas bisnis menunjukkan kematangan yang diinginkan sebagai hijau untuk kapabilitas tertentu, satu tingkat ke bawah sebagai kuning, dan dua atau lebih tingkat ke bawah sebagai merah. Warna lain mungkin menunjukkan status, seperti ungu yang menunjukkan kemampuan yang belum ada di perusahaan tetapi diinginkan, atau mungkin sebagai kemampuan yang terlalu banyak dana dan memiliki lebih banyak sumber daya daripada yang diperlukan. Analisis kesenjangan ini terkait langsung dengan proyek Arsitektur Perusahaan yang sedang berlangsung; kesenjangan hanya relevan dalam konteks kebutuhan bisnis dan memberikan fokus untuk lebih banyak pemetaan dalam fase ini atau prioritas untuk fase arsitektur selanjutnya.

### 7.5.4 Menerapkan Aliran Nilai
Aliran nilai memberikan konteks pemangku kepentingan yang berharga tentang mengapa organisasi membutuhkan kapabilitas bisnis, sementara kapabilitas bisnis menyediakan apa yang dibutuhkan organisasi agar tahap nilai tertentu berhasil.

Mulailah dengan set awal model aliran nilai untuk bisnis yang didokumentasikan dalam fase Architecture Vision. Dalam lingkup proyek Arsitektur Perusahaan tertentu, jika luasnya cukup besar, mungkin ada kebutuhan untuk aliran nilai baru yang belum ada dalam repositori.

Aliran nilai baru atau yang sudah ada dapat dianalisis dalam lingkup proyek melalui pemetaan panas (berdasarkan tahap aliran nilai) atau dengan mengembangkan kasus penggunaan di sekitar definisi aliran nilai yang lengkap (lihat Contoh Dasar di TOGAF®Panduan Serial: Value Streams). Sebuah proyek mungkin berfokus pada pemangku kepentingan tertentu, satu elemen dari nilai bisnis, atau menekankan beberapa tahapan di atas yang lain untuk mengembangkan persyaratan solusi yang lebih baik di fase selanjutnya.

Manfaat paling substantif berasal dari pemetaan hubungan antara tahapan dalam aliran nilai dengan kapabilitas bisnis, kemudian melakukan analisis kesenjangan untuk kapabilitas (seperti pemetaan panas) dalam konteks nilai bisnis yang dicapai oleh aliran nilai untuk pemangku kepentingan tertentu (lihat Memetakan Value Streams ke Kemampuan Bisnis di TOGAF®Panduan Serial: Value Streams).

### 7.5.5 Menerapkan Peta Organisasi
Peta organisasi menunjukkan unit organisasi utama, mitra, dan kelompok pemangku kepentingan yang membentuk ekosistem perusahaan. Peta tersebut juga harus menggambarkan hubungan kerja antara entitas tersebut, berbeda dari bagan organisasi yang hanya menunjukkan hubungan pelaporan hierarkis. Peta biasanya digambarkan sebagai jaringan atau jaringan hubungan dan interaksi antara berbagai entitas bisnis (lihatOrganigraphs: Menggambar Bagaimana Perusahaan Sebenarnya Bekerja, oleh Mintzberg dan Van der Heyden, 1999).

Unit bisnis adalah konsep utama yang digunakan untuk membuat peta organisasi. Sesuai dengan pandangan yang relatif tidak terbatas tentang apa yang dimaksud dengan perusahaan, perusahaan dapat menjadi satu unit bisnis untuk proyek yang sedang berjalan, dapat mencakup semua unit bisnis, atau juga termasuk pihak ketiga atau kelompok pemangku kepentingan lainnya. Interpretasi tergantung pada ruang lingkup upaya arsitektur.

Peta ini adalah elemen kunci dari Arsitektur Bisnis karena memberikan konteks organisasi untuk seluruh upaya Arsitektur Perusahaan. Sementara pemetaan kapabilitas mengungkap apa yang dilakukan bisnis dan pemetaan arus nilai memaparkan bagaimana bisnis memberikan nilai kepada pemangku kepentingan tertentu, organisasi memetakan mengidentifikasi unit bisnis atau pihak ketiga yang memiliki atau menggunakan kapabilitas tersebut dan yang berpartisipasi dalam arus nilai.

Diambil bersama dengan metode diBagian 7.5.3,Bagian 7.5.4, dan Panduan terkait, peta organisasi memberikan pemahaman tentang unit bisnis mana yang akan terlibat dalam upaya arsitektur, siapa dan kapan harus berbicara tentang persyaratan yang diberikan, dan bagaimana mengukur dampak dari berbagai keputusan.

### 7.5.6 Menerapkan Teknik Pemodelan
Teknik pemodelan dan pemetaan yang disediakan di sini adalah ekstensi yang mengimplementasikan kapabilitas bisnis, aliran nilai, dan peta organisasi yang dijelaskan di atas dalam Fase B ke dalam praktik bisnis. Mereka memperluas model operasi, yang merupakan representasi bagaimana organisasi beroperasi di berbagai domain untuk mencapai fungsinya (lihat Metode untuk Mengidentifikasi Peluang Penggunaan Ulang Proses untuk Meningkatkan Model Operasi, M. de Vries et al. ).

Selain teknik yang dijelaskan di atas (peta kemampuan, aliran nilai, dan peta organisasi), berbagai teknik pemodelan lainnya dapat digunakan, jika dianggap sesuai. Misalnya:

* **Model Aktivitas** (disebut juga Model Proses Bisnis) menjelaskan fungsi yang terkait dengan aktivitas bisnis perusahaan, pertukaran data dan/atau informasi antar aktivitas (pertukaran internal), dan pertukaran data dan/atau informasi dengan aktivitas lain yang berada di luar cakupan model (pertukaran eksternal)

Model aktivitas bersifat hierarkis. Mereka menangkap aktivitas yang dilakukan dalam proses bisnis, dan ICOM (input, kontrol, output, dan mekanisme/sumber daya yang digunakan) dari aktivitas tersebut. Model aktivitas dapat dijelaskan dengan pernyataan eksplisit aturan bisnis, yang mewakili hubungan antar ICOM. Misalnya, aturan bisnis dapat menentukan siapa yang dapat melakukan apa dalam kondisi tertentu, kombinasi input dan kontrol yang diperlukan, serta output yang dihasilkan. Salah satu teknik pembuatan model aktivitas adalah teknik pemodelan IDEF (Integrated Computer Aided Manufacturing (ICAM) DEFinition).

Object Management Group (OMG) telah mengembangkan Notasi Pemodelan Proses Bisnis™(BPMN™), standar untuk pemodelan proses bisnis yang menyertakan bahasa untuk menentukan proses bisnis, tugas/langkahnya, dan dokumen yang dihasilkan.

* **Model Kasus Penggunaan** dapat menggambarkan proses bisnis atau fungsi sistem, tergantung pada fokus upaya pemodelan

Model use-case menggambarkan proses bisnis suatu perusahaan dalam hal kasus penggunaan dan aktor yang sesuai dengan proses bisnis dan peserta organisasi (orang, organisasi, dll.). Model use case dijelaskan dalam diagram use case dan spesifikasi use case.

* **Model Kelas** mirip dengan model data logis
Sebuah model kelas menggambarkan informasi statis dan hubungan antara informasi. Model kelas juga menjelaskan perilaku informasional. Seperti banyak model lainnya, model ini juga dapat digunakan untuk memodelkan berbagai tingkat perincian. Bergantung pada maksud model, model kelas dapat mewakili entitas domain bisnis atau kelas implementasi sistem. Model domain bisnis mewakili informasi bisnis utama (kelas domain), karakteristik mereka (atribut), perilaku mereka (metode atau operasi), dan hubungan (sering disebut sebagai multiplisitas, menggambarkan berapa banyak kelas biasanya berpartisipasi dalam hubungan), dan kardinalitas ( menggambarkan partisipasi wajib atau pilihan dalam hubungan). Spesifikasi lebih lanjut menguraikan dan merinci informasi yang tidak dapat direpresentasikan dalam diagram kelas.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/510cef9d-7bbe-433d-9f65-1e4f1f7601a7)
Gambar 7-2 Diagram Kelas 

Ketiga jenis model di atas dapat direpresentasikan dalam Unified Modelling Language™(UML®),  dan berbagai alat ada untuk menghasilkan model seperti itu.
Sektor industri tertentu memiliki teknik pemodelan khusus untuk sektor yang bersangkutan. Misalnya, sektor Pertahanan menggunakan model berikut. Model-model ini harus digunakan dengan hati-hati, terutama jika lokasi dan pelaksanaan proses bisnis akan diubah dalam Arsitektur Bisnis visioner.

* Itu **Diagram Konektivitas Node** menjelaskan lokasi bisnis (simpul), "needlines" di antara mereka, dan karakteristik informasi yang dipertukarkan

Konektivitas node dapat dijelaskan pada tiga tingkatan: konseptual, logis, dan fisik. Setiap garis kebutuhan menunjukkan perlunya semacam transfer informasi antara dua node yang terhubung. Node dapat mewakili peran (misalnya, CIO), unit organisasi, lokasi atau fasilitas bisnis, dan sebagainya. Panah yang menunjukkan arah aliran informasi dianotasi untuk menjelaskan karakteristik data atau informasi — misalnya, konten, media, tingkat keamanan atau klasifikasi, ketepatan waktu, dan persyaratan untuk interoperabilitas sistem informasi.

* Itu **Matriks Pertukaran Informasi** mendokumentasikan persyaratan pertukaran informasi untuk Arsitektur Perusahaan

Persyaratan pertukaran informasi mengungkapkan hubungan di tiga entitas dasar (aktivitas, node bisnis dan elemennya, dan aliran informasi), dan fokus pada karakteristik pertukaran informasi, seperti kinerja dan keamanan. Mereka mengidentifikasi siapa yang bertukar informasi apa dengan siapa, mengapa informasi itu diperlukan, dan dengan cara apa.

### 7.5.7 Repositori Arsitektur
Sebagai bagian dari Fase B, tim arsitektur perlu mempertimbangkan sumber daya Arsitektur Bisnis relevan apa yang tersedia dari Repositori Arsitektur (lihat Bagian V,Bab 37), secara khusus:

1. Model referensi industri yang relevan dengan sektor industri organisasi
Ini adalah "Arsitektur Industri", dalam istilah Enterprise Continuum. Mereka diadakan di Perpustakaan Referensi dari Architecture Repository (lihat Bagian V,Bagian 37.3). Misalnya:

* Grup Manajemen Objek (OMG) — www.omg.org — memiliki sejumlah Gugus Tugas Domain vertikal yang mengembangkan model referensi industri yang relevan dengan domain vertikal tertentu seperti Kesehatan, Transportasi, Keuangan, dll.
* Forum TM — www.tmforum.org — telah mengembangkan model referensi terperinci yang relevan dengan industri Telekomunikasi
* Departemen dan lembaga pemerintah di berbagai negara memiliki model referensi dan kerangka kerja yang diamanatkan untuk digunakan, dimaksudkan untuk mendorong integrasi dan interoperabilitas lintas departemen
Contohnya adalah Model Referensi Bisnis Arsitektur Perusahaan Federal, yang merupakan kerangka kerja berbasis fungsi untuk menggambarkan operasi bisnis Pemerintah Federal yang independen dari lembaga yang menjalankannya.
* Arsitektur Referensi IT4IT menyediakan Rantai Nilai TI tingkat tinggi yang dapat digunakan dalam segmen TI arsitektur Anda
Arsitektur Referensi Level 1 IT4IT dapat digunakan untuk memandu pembuatan Peta Kemampuan Bisnis untuk segmen TI.


2. Tampilan Arsitektur Bisnis khusus perusahaan (peta kemampuan, peta aliran nilai, peta organisasi, dll.)
3. Blok bangunan khusus perusahaan (komponen proses, aturan bisnis, deskripsi pekerjaan, dll.)
4. Standar yang berlaku

***
# Bab 8
# Fase C: Arsitektur Sistem Informasi
Bab ini menjelaskan Arsitektur Sistem Informasi untuk proyek arsitektur, termasuk pengembangan Arsitektur Data danArsitektur  Aplikasi.
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/7368aa24-77d1-46d4-8b7a-6e3d47dc0104)

## 8.1 Tujuan (Objectives)
Tujuan Fase C adalah untuk:
* Mengembangkan Arsitektur Sistem Informasi Sasaran, menjelaskan bagaimana Arsitektur Sistem Informasi perusahaan akan memungkinkan Arsitektur Bisnis dan Visi Arsitektur, dengan cara yang membahas Pernyataan Kerja Arsitektur dan perhatian pemangku kepentingan
* Mengidentifikasi calon komponen Peta Jalan Arsitektur berdasarkan kesenjangan antara Arsitektur Baseline dan Sistem Informasi Sasaran (Data dan Aplikasi).


## 8.2 Pendekatan (Approach)
Fase C melibatkan beberapa kombinasi Arsitektur Data dan Aplikasi, dalam urutan apa pun. Advokat ada untuk kedua urutan. Misalnya, karya Steven SpewakPerencanaan Arsitektur Perusahaan (EAP)merekomendasikan pendekatan berbasis data.

Di sisi lain, sistem aplikasi utama — seperti untuk Perencanaan Sumber Daya Perusahaan (ERP), Manajemen Hubungan Pelanggan (CRM), dll. — sering menyediakan kombinasi infrastruktur teknologi dan logika aplikasi bisnis, dan beberapa organisasi menggunakan sistem berbasis aplikasi pendekatan, dimana mereka mengenali aplikasi kunci tertentu sebagai pembentuk dasar inti dari proses bisnis mission-critical, dan mengambil implementasi dan integrasi dari aplikasi inti tersebut sebagai fokus utama dari upaya arsitektur (masalah integrasi sering merupakan tantangan utama).

Deskripsi terperinci untuk Fase C diberikan secara terpisah u ntuk setiap domain arsitektur:
* Fase C: Arsitektur Sistem Informasi — Arsitektur Data (lihat Bab 9)
* Fase C: Arsitektur Sistem Informasi — Arsitektur Aplikasi (lihat Bab 10)

***
# Bab 9
# Fase C: Arsitektur Sistem Informasi — Arsitektur Data
Bab ini menjelaskan bagian Arsitektur Data dari Fase C.
## 9.1 Tujuan (Objectives)
Tujuan dari bagian Arsitektur Data dari Fase C adalah untuk:
* Mengembangkan Arsitektur Data Target yang memungkinkan Arsitektur Bisnis dan Visi Arsitektur, dengan cara yang membahas Pernyataan Kerja Arsitektur dan perhatian pemangku kepentingan
* Identifikasi calon komponen Roadmap Arsitektur berdasarkan kesenjangan antara Baseline dan Target Data Architectures

## 9.2 Masukan (Inputs)
Bagian ini mendefinisikan input ke Fase C (Arsitektur Data).

### 9.2.1 Bahan Referensi di Luar Perusahaan (Reference Materials External to the Enterprise)
* Bahan referensi arsitektur (lihat Bagian IV,Bagian 32.2.5)

### 9.2.2 Input Non-Arsitektural (Non-Architectural Inputs)
* Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17)
* Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10)
* Rencana Komunikasi (lihat Bagian IV,Bagian 32.2.12)

### 9.2.3 Input Arsitektur (Architectural Inputs)
* Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk:
1. Lingkup organisasi yang terkena dampak
2. Penilaian kematangan, kesenjangan, dan pendekatan resolusi
3. Peran dan tanggung jawab untuk tim arsitektur
4. Kendala pada pekerjaan arsitektur
5. Kebutuhan anggaran
6. Strategi tata kelola dan dukungan

* Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21, di halaman 363), termasuk: — Metode arsitektur yang disesuaikan
1. Konten arsitektur yang disesuaikan (kiriman dan artefak)
2. Alat yang dikonfigurasi dan digunakan

* Prinsip data (lihat Bagian III,Bagian 20.6.2), jika ada
* Pernyataan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.20)
* Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8)
* Repositori Arsitektur (lihat Bagian IV,Bagian 32.2.5), termasuk:
1. Blok bangunan yang dapat digunakan kembali (khususnya, definisi data saat ini)
2. Model referensi yang tersedia untuk umum
3. Model referensi khusus organisasi
4. Standar organisasi

* Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk: 
1. Arsitektur Bisnis Dasar, Versi 1.0 (terperinci), jika sesuai
2. Arsitektur Bisnis Target, Versi 1.0 (detail)
3. Arsitektur Data Dasar, Versi 0.1, jika tersedia
4. Arsitektur Data Target, Versi 0.1, jika tersedia
5. Arsitektur Aplikasi Baseline, Versi 1.0 (detail) atau Versi 0.1 (Visi) 
6. Arsitektur Aplikasi Target, Versi 1.0 (detail) atau Versi 0.1 (Visi) 
7. Arsitektur Teknologi Baseline, Versi 0.1 (Visi)
8. Arsitektur Teknologi Target, Versi 0.1 (Visi)

* Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk: 
1. Hasil analisis kesenjangan (dari Arsitektur Bisnis)
2. Persyaratan teknis yang relevan yang akan diterapkan pada fase ini

* Komponen Arsitektur Bisnis dari Roadmap Arsitektur (lihat Bagian IV,Bagian 32.2.7)

## 9.3 Langkah (Steps)
Tingkat detail yang dibahas dalam Fase C akan bergantung pada ruang lingkup dan tujuan dari upaya arsitektur secara keseluruhan.

Blok penyusun data baru yang diperkenalkan sebagai bagian dari upaya ini perlu didefinisikan secara rinci selama Fase C. Blok penyusun data yang ada untuk dibawa dan didukung di lingkungan target mungkin sudah cukup ditentukan dalam pekerjaan arsitektur sebelumnya; tetapi, jika tidak, mereka juga perlu ditentukan di Fase C.

Urutan langkah-langkah dalam fase ini serta waktu dimulai dan diselesaikan secara formal harus disesuaikan dengan situasi yang ada sesuai dengan Tata Kelola Arsitektur yang ditetapkan. Secara khusus, tentukan apakah dalam situasi ini tepat untuk melakukan pengembangan Baseline Description atau Target Architecture terlebih dahulu, seperti yang dijelaskan pada Bagian III,Bab 18.

Semua aktivitas yang telah dimulai dalam langkah-langkah ini harus ditutup selama langkah Finalisasi Arsitektur Data (lihatBagian 9.3.8). Dokumentasi yang dihasilkan dari langkah-langkah ini harus dipublikasikan secara formal dalam langkah Buat Dokumen Definisi Arsitektur (lihatBagian 9.3.9).

Langkah-langkah dalam Fase C (Arsitektur Data) adalah sebagai berikut:
* Pilih model referensi, sudut pandang, dan alat (melihat Bagian 9.3.1)
* Mengembangkan Deskripsi Arsitektur Data Baseline (lihat Bagian 9.3.2)
* Mengembangkan Deskripsi Arsitektur Data Target (lihat Bagian 9.3.3)
* Lakukan analisis kesenjangan (lihat Bagian 9.3.4)
* Tentukan kandidat komponen roadmap (lihat Bagian 9.3.5)
* Selesaikan dampak di Lanskap Arsitektur (lihat Bagian 9.3.6)
* Lakukan tinjauan pemangku kepentingan formal (lihat Bagian 9.3.7)
* Finalisasi Arsitektur Data (lihat Bagian 9.3.8)
* Buat Dokumen Definisi Arsitektur (lihat Bagian 9.3.9)

### 9.3.1 Memilih Model Referensi, Sudut Pandang, dan Alat (Select Reference Models, Viewpoints, and Tools)
Tinjau dan validasi (atau hasilkan, jika perlu) kumpulan prinsip data. Ini biasanya akan menjadi bagian dari seperangkat Prinsip Arsitektur yang menyeluruh. Panduan untuk mengembangkan dan menerapkan prinsip, dan kumpulan sampel prinsip data, diberikan di Bagian III,Bab 20.

Pilih sumber daya Arsitektur Data yang relevan (model referensi, pola, dll.) berdasarkan penggerak bisnis, pemangku kepentingan, masalah, dan Arsitektur Bisnis.

Pilih sudut pandang Arsitektur Data yang relevan (misalnya, pemangku kepentingan data — badan pengatur, pengguna, generator, subjek, auditor, dll.; berbagai dimensi waktu — waktu nyata, periode pelaporan, digerakkan oleh peristiwa, dll.; lokasi; proses bisnis ); yaitu, hal-hal yang akan memungkinkan arsitek mendemonstrasikan bagaimana perhatian pemangku kepentingan ditangani dalam Arsitektur Data.

Identifikasi alat dan teknik yang sesuai (termasuk formulir) yang akan digunakan untuk pengambilan data, pemodelan, dan analisis, terkait dengan sudut pandang yang dipilih. Bergantung pada tingkat kecanggihan yang dijamin, ini dapat terdiri dari dokumen atau spreadsheet sederhana, atau alat dan teknik pemodelan yang lebih canggih seperti model manajemen data, model data, dll.

Contoh teknik pemodelan data adalah:
* Diagram entitas-hubungan
* Diagram kelas

#### 9.3.1.1 Menentukan Keseluruhan Proses Pemodelan (Determine Overall Modeling Process)
Untuk setiap sudut pandang, pilih model yang diperlukan untuk mendukung tampilan spesifik yang diperlukan, dengan menggunakan alat atau metode yang dipilih.
Pastikan bahwa semua kekhawatiran pemangku kepentingan tercakup. Jika tidak, buat model baru untuk mengatasi masalah yang tidak tercakup, atau tingkatkan model yang ada (lihat di atas).
Proses yang disarankan untuk mengembangkan Arsitektur Data adalah sebagai berikut:
* Kumpulkan model terkait data dari materi Arsitektur Bisnis dan Arsitektur Aplikasi yang ada
* Merasionalkan persyaratan data dan menyelaraskan dengan katalog dan model data perusahaan yang ada; ini memungkinkan pengembangan inventaris data dan hubungan entitas
* Perbarui dan kembangkan matriks di seluruh arsitektur dengan menghubungkan data ke layanan bisnis, fungsi bisnis, hak akses, dan aplikasi
* Rumit tampilan Arsitektur Data dengan memeriksa bagaimana data dibuat, didistribusikan, dimigrasikan, diamankan, dan diarsipkan


#### 9.3.1.2 Mengidentifikasi Katalog Blok Bangunan Data yang Diperlukan (Identify Required Catalogs of Data Building Blocks)
Inventaris data organisasi diambil sebagai katalog dalam Repositori Arsitektur. Katalog bersifat hierarkis dan menangkap komposisi entitas metamodel dan juga dekomposisi di seluruh entitas model terkait (misalnya, komponen data logis→komponen data fisik→entitas data).

Katalog membentuk bahan mentah untuk pengembangan matriks dan diagram dan juga bertindak sebagai sumber utama untuk mengelola bisnis dan kapabilitas TI.

Selama fase Arsitektur Bisnis, diagram Layanan Bisnis/Informasi dibuat yang menunjukkan entitas data utama yang diperlukan oleh layanan bisnis utama. Ini adalah prasyarat untuk kegiatan Arsitektur Data yang sukses.

Dengan menggunakan ketertelusuran dari aplikasi ke fungsi bisnis ke entitas data yang melekat dalam kerangka konten, dimungkinkan untuk membuat inventarisasi data yang diperlukan untuk mendukung Visi Arsitektur.

Setelah persyaratan data dikonsolidasikan dalam satu lokasi, dimungkinkan untuk menyempurnakan inventarisasi data untuk mencapai konsistensi semantik dan untuk menghilangkan kesenjangan dan tumpang tindih.

Katalog berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Data: 
* Katalog Entitas Data/Komponen Data

Struktur katalog didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

#### 9.3.1.3 Mengidentifikasi Matriks yang Diperlukan (Identify Required Matrices)
Matriks menunjukkan hubungan inti antara entitas model terkait.

Matriks membentuk bahan mentah untuk pengembangan diagram dan juga bertindak sebagai sumber utama untuk penilaian dampak.

Pada tahap ini, matriks entitas ke aplikasi dapat diproduksi untuk memvalidasi pemetaan ini. Bagaimana data dibuat, dipelihara, diubah, dan diteruskan ke aplikasi lain, atau digunakan oleh aplikasi lain, sekarang akan mulai dipahami. Kesenjangan yang jelas seperti entitas yang sepertinya tidak pernah dibuat oleh aplikasi atau data yang dibuat tetapi tidak pernah digunakan, perlu diperhatikan untuk analisis kesenjangan selanjutnya.

Inventarisasi data yang dirasionalisasi dapat digunakan untuk memperbarui dan memperbaiki diagram arsitektur tentang bagaimana data berhubungan dengan aspek arsitektur lainnya.

Setelah pembaruan ini dibuat, mungkin tepat untuk melakukan iterasi singkat Arsitektur Aplikasi untuk mengatasi perubahan yang teridentifikasi.

Matriks berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Data:
* Entitas Data/Fungsi Bisnis (menunjukkan data mana yang mendukung fungsi mana dan fungsi bisnis mana yang memiliki data mana)
* Layanan/Informasi Bisnis (dikembangkan selama fase Arsitektur Bisnis)
* Aplikasi/Data (dikembangkan di seluruh fase Arsitektur Aplikasi dan Arsitektur Data)

Struktur matriks didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

#### 9.3.1.4 Identifikasi Diagram yang Diperlukan (Identify Required Diagrams)
Diagram menyajikan informasi Arsitektur Data dari sekumpulan perspektif (sudut pandang) yang berbeda sesuai dengan kebutuhan pemangku kepentingan.

Setelah entitas data disempurnakan, diagram hubungan antara entitas dan atributnya dapat dibuat.

Penting untuk dicatat pada tahap ini bahwa informasi mungkin merupakan campuran data tingkat perusahaan (dari penyedia layanan sistem dan informasi vendor paket) dan data tingkat lokal yang disimpan dalam database dan spreadsheet pribadi.

Tingkat detail yang dimodelkan perlu dinilai dengan hati-hati. Beberapa model data sistem fisik akan ada hingga tingkat yang sangat rinci; yang lain hanya akan memiliki entitas inti yang dimodelkan. Tidak semua model data akan terus diperbarui karena aplikasi telah dimodifikasi dan diperpanjang dari waktu ke waktu. Penting untuk mencapai keseimbangan dalam tingkat detail yang disediakan (misalnya, mereproduksi skema data fisik sistem terperinci yang ada atau menyajikan peta proses dan persyaratan data tingkat tinggi, menyoroti dua tampilan ekstrem).

Diagram berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Data:
* Diagram Data Konseptual
* Diagram Data Logis
* Diagram Diseminasi Data
* Diagram Siklus Hidup Data
* Diagram Keamanan Data
* Diagram Migrasi Data

#### 9.3.1.5 Mengidentifikasi Jenis Persyaratan yang Dikumpulkan (Identify Types of Requirement to be Collected)
Setelah katalog, matriks, dan diagram Arsitektur Data telah dikembangkan, pemodelan arsitektur diselesaikan dengan memformalkan persyaratan yang berfokus pada data untuk mengimplementasikan Arsitektur Target.

Persyaratan ini mungkin:
* Berhubungan dengan domain data
* Memberikan input persyaratan ke Arsitektur Aplikasi dan Teknologi
* Berikan panduan terperinci untuk direfleksikan selama desain dan implementasi untuk memastikan bahwa solusi memenuhi persyaratan arsitektur asli

Dalam langkah ini, arsitek harus mengidentifikasi persyaratan yang harus dipenuhi oleh arsitektur (lihatBagian 16.5.2).

### 9.3.2 Mengembangkan Deskripsi Arsitektur Data Baseline
Kembangkan Deskripsi Baseline dari Arsitektur Data yang ada, sejauh yang diperlukan untuk mendukung Arsitektur Data Target. Cakupan dan tingkat detail yang akan ditentukan akan tergantung pada sejauh mana elemen data yang ada kemungkinan akan dibawa ke dalam Arsitektur Data Target, dan pada apakah ada deskripsi arsitektur, seperti yang dijelaskan dalamBagian 9.5. Sedapat mungkin, identifikasi blok bangunan Arsitektur Data yang relevan, dengan menggambarkan Repositori Arsitektur (lihat Bagian V,Bab 37).

Jika model arsitektur baru perlu dikembangkan untuk memenuhi kepentingan pemangku kepentingan, gunakan model yang diidentifikasi dalam Langkah 1 sebagai panduan untuk membuat konten arsitektur baru untuk menjelaskan Arsitektur Baseline

### 9.3.3 Mengembangkan Deskripsi Arsitektur Data Sasaran
Kembangkan Deskripsi Target untuk Arsitektur Data, sejauh yang diperlukan untuk mendukung Visi Arsitektur dan Arsitektur Bisnis Sasaran. Cakupan dan tingkat detail yang akan ditentukan akan bergantung pada relevansi elemen data untuk mencapai Arsitektur Target, dan pada apakah ada deskripsi arsitektur. Sedapat mungkin, identifikasi blok bangunan Arsitektur Data yang relevan, dengan menggambarkan Repositori Arsitektur (lihat Bagian V,Bab 37).

Jika model arsitektur baru perlu dikembangkan untuk memenuhi perhatian pemangku kepentingan, gunakan model yang diidentifikasi dalam Langkah 1 sebagai panduan untuk membuat konten arsitektur baru untuk menjelaskan Arsitektur Target.

### 9.3.4 Lakukan Analisis Kesenjangan
Verifikasi model arsitektur untuk konsistensi dan akurasi internal:
* Lakukan analisis trade-off untuk menyelesaikan konflik (jika ada) di antara pandangan yang berbeda
* Validasi bahwa model mendukung prinsip, tujuan, dan kendala
* Catat perubahan pada sudut pandang yang direpresentasikan dalam model yang dipilih dari Repositori Arsitektur, dan dokumen
* Uji model arsitektur untuk kelengkapan terhadap persyaratan

Identifikasi kesenjangan antara Baseline dan Target, dengan menggunakan teknik analisis kesenjangan seperti yang dijelaskan pada Bagian III,Bab 23.

### 9.3.5 Menentukan Komponen Kandidat Roadmap
Setelah pembuatan Baseline Architecture, Target Architecture, dan gap analysis, data roadmap diperlukan untuk memprioritaskan aktivitas pada fase mendatang.

Peta jalan Arsitektur Data awal ini akan digunakan sebagai bahan baku untuk mendukung definisi yang lebih terperinci dari peta jalan lintas disiplin yang terkonsolidasi dalam fase Peluang & Solusi.

### 9.3.6 Menyelesaikan Dampak di Lanskap Arsitektur
Setelah Arsitektur Data selesai, perlu untuk memahami dampak atau implikasi yang lebih luas.

Pada tahap ini, artefak arsitektur lain dalam Lanskap Arsitektur harus diperiksa untuk mengidentifikasi:
* Apakah Arsitektur Data ini berdampak pada arsitektur yang sudah ada sebelumnya?
* Apakah perubahan terbaru telah dilakukan yang berdampak pada Arsitektur Data?
* Apakah ada peluang untuk memanfaatkan pekerjaan dari Arsitektur Data ini di area lain dalam organisasi?
* Apakah Arsitektur Data ini memengaruhi proyek lain (termasuk yang direncanakan maupun yang sedang berjalan)?
* Apakah Arsitektur Data ini akan terpengaruh oleh proyek lain (termasuk yang direncanakan maupun yang sedang berjalan)?

### 9.3.7 Melakukan Tinjauan Pemangku Kepentingan Formal
Periksa motivasi asli untuk proyek arsitektur dan Pernyataan Pekerjaan Arsitektur terhadap Arsitektur Data yang diusulkan. Lakukan analisis dampak untuk mengidentifikasi area apa pun di mana Arsitektur Bisnis dan Aplikasi (misalnya, praktik bisnis) mungkin perlu diubah untuk mengakomodasi perubahan dalam Arsitektur Data (misalnya, perubahan pada formulir atau prosedur, aplikasi, atau sistem basis data).

Jika dampaknya signifikan, ini mungkin memerlukan peninjauan kembali Arsitektur Bisnis dan Aplikasi.

Identifikasi area mana pun di mana Arsitektur Aplikasi (jika dihasilkan pada titik ini) mungkin diperlukan untuk mengubah memenuhi perubahan dalam Arsitektur Data (atau untuk mengidentifikasi kendala pada Arsitektur Aplikasi yang akan dirancang).

Jika dampaknya signifikan, mungkin tepat untuk melakukan iterasi singkat Arsitektur Aplikasi pada saat ini.
Identifikasi kendala apa pun pada Arsitektur Teknologi yang akan dirancang, perbaiki Arsitektur Data yang diusulkan hanya jika perlu.

### 9.3.8 Finalisasi Arsitektur Data
* Pilih standar untuk setiap blok penyusun, gunakan kembali sebanyak mungkin dari model referensi yang dipilih dari Repositori Arsitektur
* Sepenuhnya mendokumentasikan setiap blok bangunan
* Melakukan pemeriksaan silang akhir dari keseluruhan arsitektur terhadap persyaratan bisnis; mendokumentasikan alasan untuk keputusan blok bangunan dalam dokumen arsitektur
* Mendokumentasikan laporan ketertelusuran persyaratan akhir
* Dokumentasikan pemetaan akhir arsitektur dalam Architecture Repository; dari blok bangunan yang dipilih, identifikasi yang mungkin digunakan kembali, dan publikasikan melalui Repositori Arsitektur
* Finalisasi semua produk kerja, seperti analisis kesenjangan

### 9.3.9 Buat Dokumen Definisi Arsitektur
Dokumentasikan alasan untuk membuat keputusan blok dalam Dokumen Definisi Arsitektur.
Persiapkan bagian Arsitektur Data dari Dokumen Definisi Arsitektur, yang terdiri dari beberapa atau semua:

* Model data bisnis
* Model data logis
* Model proses pengelolaan data
* Matriks Entitas Data/Fungsi Bisnis
* Persyaratan interoperabilitas data (misalnya, skema XML, kebijakan keamanan)
* Jika sesuai, gunakan laporan dan/atau grafik yang dihasilkan oleh alat pemodelan untuk mendemonstrasikan tampilan utama arsitektur; mengarahkan dokumen untuk ditinjau oleh pemangku kepentingan yang relevan, dan memasukkan umpan balik

## 9.4 Keluaran (Outputs)
Keluaran Fase C (Arsitektur Data) dapat mencakup, tetapi tidak terbatas pada:
1. Versi pengiriman fase Architecture Vision yang disempurnakan dan diperbarui, jika berlaku:
* — Pernyataan Karya Arsitektur (lihat Bagian IV,Bagian 32.2.20), diperbarui jika perlu
* — Prinsip data yang divalidasi (lihat Bagian III,Bagian 20.6.2), atau prinsip data baru (jika dihasilkan di sini)

2. Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk:  
* — Arsitektur Data Dasar, Versi 1.0, jika sesuai
* — Arsitektur Data Target, Versi 1.0
> 1. — Model data bisnis
> 1. — Model data logis
> 1. — Model proses pengelolaan data
> 1. — Matriks Entitas Data/Fungsi Bisnis
* — Tampilan yang sesuai dengan sudut pandang yang dipilih yang 


3. Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk persyaratan Arsitektur Data seperti:
* — Hasil analisis kesenjangan
* — Persyaratan interoperabilitas data
* — Persyaratan teknis yang relevan yang akan diterapkan pada evolusi siklus pengembangan arsitektur ini
* — Kendala pada Arsitektur Teknologi yang akan dirancang
* — Persyaratan bisnis yang diperbarui, jika sesuai
* — Persyaratan aplikasi yang diperbarui, jika sesuai


4. Komponen Arsitektur Data dari Roadmap Arsitektur (lihat Bagian IV,Bagian 32.2.7) Keluaran dapat mencakup beberapa atau semua hal berikut:
5. Katalog:
* — Katalog Entitas Data/Komponen Data
6. Matriks:
* — Matriks Entitas Data/Fungsi Bisnis
* — Matriks Aplikasi/Data

7. Diagram:
* — Diagram Data Konseptual
* — Diagram Data Logis
* — Diagram Diseminasi Data
* — Diagram Keamanan Data
* — Diagram Migrasi Data
* — Diagram Siklus Hidup Data

## 9.5 Pendekatan (Approach)
### 9.5.1 Pertimbangan Utama untuk Arsitektur Data
#### 9.5.1.1 Manajemen Data
Ketika sebuah perusahaan telah memilih untuk melakukan transformasi arsitektur skala besar, penting untuk memahami dan mengatasi masalah manajemen data. Pendekatan terstruktur dan komprehensif untuk manajemen data memungkinkan penggunaan data yang efektif untuk memanfaatkan keunggulan kompetitifnya.
Pertimbangan meliputi:

* Definisi yang jelas tentang komponen aplikasi mana dalam lanskap yang akan berfungsi sebagai sistem pencatatan atau referensi untuk data master perusahaan
* Apakah akan ada standar perusahaan yang harus diadopsi oleh semua komponen aplikasi, termasuk paket perangkat lunak?
* (Pada dasarnya, paket bisa bersifat preskriptif tentang model data dan mungkin tidak fleksibel.)
* Memahami dengan jelas bagaimana entitas data digunakan oleh fungsi, proses, dan layanan bisnis
* Pahami dengan jelas bagaimana dan di mana entitas data perusahaan dibuat, disimpan, dipindahkan, dan dilaporkan
* Bagaimana tingkat dan kompleksitas transformasi data yang diperlukan untuk mendukung kebutuhan pertukaran informasi antar aplikasi?
* Apa persyaratan untuk perangkat lunak dalam mendukung integrasi data dengan pelanggan dan pemasok perusahaan (misalnya, penggunaan alat ETL selama migrasi data, alat pembuatan profil data untuk mengevaluasi kualitas data, dll.)?

#### 9.5.1.2 Migrasi Data
Saat aplikasi yang ada diganti, akan ada kebutuhan penting untuk memigrasikan data (master, transaksional, dan referensi) ke aplikasi baru. Arsitektur Data harus mengidentifikasi persyaratan migrasi data dan juga memberikan indikator tingkat transformasi, penyiangan, dan pembersihan yang akan diperlukan untuk menyajikan data dalam format yang memenuhi persyaratan dan batasan aplikasi target. Tujuannya agar aplikasi target memiliki data berkualitas saat diisi. Pertimbangan utama lainnya adalah untuk memastikan bahwa definisi data umum di seluruh perusahaan dibuat untuk mendukung transformasi.

#### 9.5.1.3 Tata Kelola Data
Pertimbangan tata kelola data memastikan bahwa perusahaan memiliki dimensi yang diperlukan untuk memungkinkan transformasi, sebagai berikut:
* Struktur (Structure): dimensi ini berkaitan dengan apakah perusahaan memiliki struktur organisasi yang diperlukan dan badan standar untuk mengelola aspek entitas data dari transformasi
* Sistem manajemen (Management System): di sini perusahaan harus memiliki sistem manajemen yang diperlukan dan program terkait data untuk mengelola aspek tata kelola entitas data di sepanjang siklus hidupnya
* Rakyat (People): dimensi ini membahas keterampilan dan peran terkait data apa yang dibutuhkan perusahaan untuk transformasi

Jika perusahaan kekurangan sumber daya dan keterampilan tersebut, perusahaan harus mempertimbangkan untuk memperoleh keterampilan penting tersebut atau melatih sumber daya internal yang ada untuk memenuhi persyaratan melalui program pembelajaran yang terdefinisi dengan baik.

### 9.5.2 Repositori Arsitektur
Sebagai bagian dari fase ini, tim arsitektur perlu mempertimbangkan sumber daya Arsitektur Data relevan apa yang tersedia di Repositori Arsitektur * organisasi (lihat Bagian V,Bab 37), khususnya, model data umum yang relevan dengan sektor "vertikal" industri organisasi. Misalnya:
* Energistik®— Standar Pertukaran Data untuk Industri Hulu Minyak & Gas (Energistics®—Data Exchange Standards for the Upstream Oil & Gas Industry)
* Model Pertukaran Informasi Nasional (Pemerintah AS) (National Information Exchange Model (US Government))
* Model Data Operasional ARTS dan Model Gudang Data ARTS (Ritel) (The ARTS Operational Data Model and the ARTS Data Warehouse Model (Retail))

***
# Bab 10
# Fase C: Arsitektur Sistem Informasi — Arsitektur Aplikasi
       (_Information Systems Architectures — Application Architecture_)

Bab ini menjelaskan bagian Arsitektur Aplikasi dari Fase C.

## 10.1 Tujuan
Tujuan dari bagian Arsitektur Aplikasi dari Fase C adalah untuk:
* Mengembangkan Arsitektur Aplikasi Target yang memungkinkan Arsitektur Bisnis dan Visi Arsitektur, dengan cara yang membahas Pernyataan Kerja Arsitektur dan perhatian pemangku kepentingan
* Identifikasi calon komponen Roadmap Arsitektur berdasarkan kesenjangan antara Baseline dan Arsitektur Aplikasi Target


## 10.2 Masukan
Bagian ini mendefinisikan input ke Fase C (Arsitektur Aplikasi).

### 10.2.1 Bahan Referensi di Luar Perusahaan
* Bahan referensi arsitektur (lihat Bagian IV,Bagian 32.2.5)

### 10.2.2 Input Non-Arsitektural
* Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17)
* Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10)
* Rencana Komunikasi (lihat Bagian IV,Bagian 32.2.12)

### 10.2.3 Input Arsitektur
1. Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk: 
* Lingkup organisasi yang terkena dampak
* Penilaian kematangan, kesenjangan, dan pendekatan resolusi
* Peran dan tanggung jawab untuk tim arsitektur
* Kendala pada pekerjaan arsitektur
* Kebutuhan anggaran
* Strategi tata kelola dan dukungan

2. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
* Metode arsitektur yang disesuaikan
* Konten arsitektur yang disesuaikan (kiriman dan artefak)
* Alat yang dikonfigurasi dan digunakan

3. Prinsip-prinsip penerapan (lihat Bagian III,Bagian 20.6.3), jika ada
4. Pernyataan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.20)
5. Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8)
6. Repositori Arsitektur (lihat Bagian IV,Bagian 32.2.5), termasuk:
* Blok bangunan yang dapat digunakan kembali
* Model referensi yang tersedia untuk umum
* Model referensi khusus organisasi
* Standar organisasi

7. Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk:
* Arsitektur Bisnis Dasar, Versi 1.0 (terperinci), jika sesuai
* Arsitektur Bisnis Target, Versi 1.0 (detail)
* Arsitektur Data Dasar, Versi 1.0 (terperinci), atau Versi 0.1 (Visi)
* Arsitektur Data Target, Versi 1.0 (detail), atau Versi 0.1 (Visi)
* Arsitektur Aplikasi Dasar, Versi 0.1, jika sesuai dan jika tersedia 
* Arsitektur Aplikasi Target, Versi 0.1, jika tersedia
* Arsitektur Teknologi Dasar, Versi 0.1 (Visi)
* Arsitektur Teknologi Target, Versi 0.1 (Visi)

8. Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk: 
* Hasil analisis kesenjangan (dari Arsitektur Bisnis dan Arsitektur Data, jika tersedia) 
* Persyaratan teknis relevan yang akan diterapkan pada fase ini

9. Komponen Arsitektur Bisnis dan Data dari Roadmap Arsitektur, jika tersedia (lihat Bagian IV,Bagian 32.2.7)

## 10.3 Langkah
Tingkat detail yang dibahas dalam Fase C akan bergantung pada ruang lingkup dan tujuan dari upaya arsitektur secara keseluruhan.

Blok bangunan aplikasi baru yang diperkenalkan sebagai bagian dari upaya ini perlu didefinisikan secara rinci selama Fase C. Blok bangunan aplikasi yang ada untuk dibawa dan didukung di lingkungan target mungkin sudah cukup ditentukan dalam pekerjaan arsitektur sebelumnya; tetapi, jika tidak, mereka juga perlu ditentukan di Fase C.

Urutan langkah-langkah dalam fase ini serta waktu dimulai dan diselesaikan secara formal harus disesuaikan dengan situasi yang dihadapi sesuai dengan Tata Kelola Arsitektur yang ditetapkan. Secara khusus, tentukan apakah dalam situasi ini tepat untuk melakukan pengembangan Baseline Description atau Target Architecture terlebih dahulu, seperti yang dijelaskan pada Bagian III,Bab 18.

Semua aktivitas yang telah dimulai dalam langkah-langkah ini harus ditutup selama langkah Finalisasi Arsitektur Aplikasi (lihatBagian 10.3.8). Dokumentasi yang dihasilkan dari langkah-langkah ini harus dipublikasikan secara formal dalam langkah Buat Dokumen Definisi Arsitektur (lihatBagian 10.3.9).

Langkah-langkah dalam Fase C (Arsitektur Aplikasi) adalah sebagai berikut:
* Pilih model referensi, sudut pandang, dan alat (lihatBagian 10.3.1)
* Mengembangkan Deskripsi Arsitektur Aplikasi Baseline (lihatBagian 10.3.2)
* Mengembangkan Deskripsi Arsitektur Aplikasi Target (lihatBagian 10.3.3)
* Lakukan analisis kesenjangan (lihatBagian 10.3.4)
* Tentukan kandidat komponen roadmap (lihatBagian 10.3.5)
* Selesaikan dampak di Lanskap Arsitektur (lihatBagian 10.3.6)
* Lakukan tinjauan pemangku kepentingan formal (lihatBagian 10.3.7)
* Finalisasi Arsitektur Aplikasi (lihatBagian 10.3.8)
* Buat Dokumen Definisi Arsitektur (lihatBagian 10.3.9)

### 10.3.1 Memilih Model Referensi, Sudut Pandang, dan Alat
Tinjau dan validasi (atau hasilkan, jika perlu) kumpulan prinsip aplikasi. Ini biasanya akan menjadi bagian dari seperangkat Prinsip Arsitektur yang menyeluruh. Pedoman untuk mengembangkan dan menerapkan prinsip-prinsip, dan satu set contoh prinsip-prinsip penerapan, diberikan di Bagian III,Bab 20.

Pilih sumber daya Arsitektur Aplikasi yang relevan (model referensi, pola, dll.) dari Repositori Arsitektur, berdasarkan penggerak bisnis, pemangku kepentingan, dan perhatian mereka.

Pilih sudut pandang Arsitektur Aplikasi yang relevan (misalnya, pemangku kepentingan aplikasi — sudut pandang yang relevan dengan pengguna aplikasi fungsional dan individual, dll.); yaitu, hal-hal yang akan memungkinkan arsitek mendemonstrasikan bagaimana perhatian pemangku kepentingan ditangani dalam Arsitektur Aplikasi.

Identifikasi alat dan teknik yang sesuai untuk digunakan untuk pengambilan, pemodelan, dan analisis, terkait dengan sudut pandang yang dipilih. Bergantung pada tingkat kecanggihan yang dijamin, ini dapat terdiri dari dokumen atau spreadsheet sederhana, atau alat dan teknik pemodelan yang lebih canggih.

Pertimbangkan untuk menggunakan deskripsi logika bisnis platform-independen. Misalnya, Arsitektur Berbasis Model OMG®(MDA®) menawarkan pendekatan untuk memodelkan Arsitektur Aplikasi yang menjaga logika bisnis dari perubahan pada platform dasar dan teknologi implementasi.

#### 10.3.1.1 Menentukan Keseluruhan Proses Pemodelan
Untuk setiap sudut pandang, pilih model yang diperlukan untuk mendukung tampilan spesifik yang diperlukan, dengan menggunakan alat atau metode yang dipilih.

Pastikan bahwa semua kekhawatiran pemangku kepentingan tercakup. Jika tidak, buat model baru untuk mengatasi masalah yang tidak tercakup, atau tingkatkan model yang ada (lihat di atas).

Proses yang disarankan untuk mengembangkan Arsitektur Aplikasi adalah sebagai berikut:
* Memahami daftar aplikasi atau komponen aplikasi yang dibutuhkan, berdasarkan Application Portfolio baseline, apa saja persyaratannya, dan ruang lingkup Business Architecture
* Sederhanakan aplikasi yang rumit dengan menguraikannya menjadi dua aplikasi atau lebih
* Pastikan kumpulan definisi aplikasi konsisten secara internal, dengan menghapus fungsionalitas duplikat sejauh mungkin, dan menggabungkan aplikasi serupa menjadi satu
* Mengidentifikasi aplikasi logis dan aplikasi fisik yang paling tepat
* Kembangkan matriks di seluruh arsitektur dengan menghubungkan aplikasi ke layanan bisnis, fungsi bisnis, data, proses, dll.
* Menguraikan serangkaian tampilan Arsitektur Aplikasi dengan memeriksa bagaimana aplikasi akan berfungsi, menangkap integrasi, migrasi, pengembangan, dan masalah operasiona

Tingkat dan ketelitian dekomposisi yang diperlukan bervariasi dari satu perusahaan ke perusahaan lainnya, serta di dalam perusahaan, dan arsitek harus mempertimbangkan tujuan, sasaran, ruang lingkup, dan tujuan perusahaan dari upaya Arsitektur Perusahaan untuk menentukan tingkat dekomposisi.

Tingkat perincian harus cukup untuk memungkinkan identifikasi kesenjangan dan ruang lingkup paket pekerjaan kandidat.

#### 10.3.1.2 Mengidentifikasi Katalog Blok Bangunan Aplikasi yang Diperlukan
Portofolio Aplikasi organisasi diambil sebagai katalog dalam Repositori Arsitektur. Katalog bersifat hierarkis dan menangkap komposisi entitas metamodel dan juga dekomposisi di seluruh entitas model terkait (mis., komponen aplikasi logis→komponen aplikasi fisik→layanan sistem informasi).

Katalog membentuk bahan mentah untuk pengembangan matriks dan diagram dan juga bertindak sebagai sumber utama untuk mengelola bisnis dan kapabilitas TI.

Struktur katalog didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

Katalog berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Aplikasi:
* Katalog Portofolio Aplikasi
* Katalog antarmuka

#### 10.3.1.3 Mengidentifikasi Matriks yang Diperlukan
Matriks menunjukkan hubungan inti antara entitas model terkait.

Matriks membentuk bahan mentah untuk pengembangan diagram dan juga bertindak sebagai sumber utama untuk penilaian dampak.

Setelah Portofolio Aplikasi dasar telah disusun, perlu untuk memetakan aplikasi untuk tujuan mereka dalam mendukung bisnis. Pemetaan awal harus fokus pada layanan bisnis dalam Arsitektur Bisnis, karena ini adalah tingkat perincian di mana keputusan yang signifikan secara arsitektural kemungkinan besar diperlukan.

Setelah aplikasi dipetakan ke layanan bisnis, juga dimungkinkan untuk membuat asosiasi dari aplikasi ke data, melalui diagram informasi bisnis yang dikembangkan selama Arsitektur Bisnis.

Jika sudah tersedia, model data aplikasi dasar dapat digunakan untuk memvalidasi Arsitektur Bisnis dan juga untuk mengidentifikasi data mana yang disimpan secara lokal dan mana yang diakses dari jarak jauh.

Fase Arsitektur Data akan fokus pada isu-isu ini, jadi pada titik ini mungkin tepat untuk melakukan iterasi singkat Arsitektur Data jika dianggap berharga untuk lingkup keterlibatan arsitektur.

Menggunakan informasi yang ada di katalog aplikasi dasar, Arsitektur Aplikasi harus mengidentifikasi ketergantungan pengguna dan organisasi pada aplikasi. Kegiatan ini akan mendukung perencanaan keadaan di masa mendatang dengan menentukan komunitas pengguna yang terkena dampak dan juga memfasilitasi pengelompokan aplikasi berdasarkan jenis pengguna atau lokasi pengguna.

Komunitas pengguna utama yang harus dipertimbangkan secara khusus adalah organisasi pendukung operasional. Kegiatan ini harus memeriksa ketergantungan aplikasi pada kemampuan operasi bersama dan menghasilkan diagram tentang bagaimana setiap aplikasi dioperasikan dan dikelola secara efektif.

Secara khusus mempertimbangkan kebutuhan komunitas operasional dapat mengidentifikasi persyaratan untuk kemampuan dan aplikasi tata kelola yang baru atau yang diperluas.

Matriks berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Aplikasi:
* Matriks Aplikasi/Organisasi
* Matriks Peran/Aplikasi
* Matriks Interaksi Aplikasi
* Matriks Aplikasi/Fungsi

Struktur matriks didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

#### 10.3.1.4 Identifikasi Diagram yang Diperlukan
Diagram menyajikan informasi Arsitektur Aplikasi dari sekumpulan perspektif (sudut pandang) yang berbeda sesuai dengan kebutuhan pemangku kepentingan.
Setelah fungsionalitas yang diinginkan dari aplikasi diketahui, perlu dilakukan penilaian internal tentang bagaimana aplikasi sebaiknya disusun untuk memenuhi persyaratannya.

Dalam kasus aplikasi paket, kemungkinan besar aplikasi tersebut mendukung sejumlah opsi konfigurasi, modul tambahan, atau layanan aplikasi yang dapat diterapkan ke solusi. Untuk aplikasi yang dikembangkan secara khusus, perlu untuk mengidentifikasi struktur aplikasi tingkat tinggi dalam hal modul atau subsistem sebagai landasan untuk mengatur aktivitas desain.

Diagram berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Aplikasi:
* Diagram Komunikasi Aplikasi
* Aplikasi dan Diagram Lokasi Pengguna
* Diagram Pengelolaan Perusahaan
* Diagram Realisasi Proses/Aplikasi
* Diagram Migrasi Aplikasi
* Diagram Distribusi Perangkat Lunak
* Diagram Rekayasa Perangkat Lunak
* Diagram Kasus Penggunaan Aplikasi

Struktur diagram didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

#### 10.3.1.5 Mengidentifikasi Jenis Persyaratan yang Dikumpulkan
Setelah katalog, matriks, dan diagram Arsitektur Aplikasi telah dikembangkan, pemodelan arsitektur diselesaikan dengan memformalkan persyaratan yang berfokus pada aplikasi untuk mengimplementasikan Arsitektur Target.

Persyaratan ini mungkin:
* Berkaitan dengan domain aplikasi
* Memberikan masukan persyaratan ke dalam Arsitektur Data dan Teknologi
* Berikan panduan terperinci untuk direfleksikan selama desain dan implementasi untuk memastikan bahwa solusi memenuhi persyaratan arsitektur asli

Dalam langkah ini, arsitek harus mengidentifikasi persyaratan yang harus dipenuhi oleh arsitektur (lihatBagian 16.5.2).

### 10.3.2 Mengembangkan Deskripsi Arsitektur Aplikasi Baseline
Kembangkan Deskripsi Dasar dari Arsitektur Aplikasi yang ada, sejauh yang diperlukan untuk mendukung Arsitektur Aplikasi Target. Cakupan dan tingkat detail yang akan ditentukan akan tergantung pada sejauh mana aplikasi yang ada kemungkinan akan dibawa ke Arsitektur Aplikasi Target, dan pada apakah Deskripsi Arsitektur ada, seperti yang dijelaskan dalamBagian 10.5. Sedapat mungkin, identifikasi blok bangunan Arsitektur Aplikasi yang relevan, menggambar di Repositori Arsitektur (lihat Bagian V,Bab 37). Jika belum ada dalam Repositori Arsitektur, tentukan setiap aplikasi sesuai dengan katalog Portofolio Aplikasi (lihat Bagian IV,Bab 30).

Jika model arsitektur baru perlu dikembangkan untuk memenuhi kepentingan pemangku kepentingan, gunakan model yang diidentifikasi dalam Langkah 1 sebagai panduan untuk membuat konten arsitektur baru untuk menjelaskan Arsitektur Baseline.

### 10.3.3 Mengembangkan Deskripsi Arsitektur Aplikasi Target
Kembangkan Deskripsi Target untuk Arsitektur Aplikasi, sejauh yang diperlukan untuk mendukung Visi Arsitektur, Arsitektur Bisnis Target, dan Arsitektur Data Target. Lingkup dan tingkat detail yang akan ditentukan akan bergantung pada relevansi elemen aplikasi untuk mencapai Visi Arsitektur Target, dan pada apakah ada deskripsi arsitektural. Sedapat mungkin, identifikasi blok bangunan Arsitektur Aplikasi yang relevan, menggambar di Repositori Arsitektur (lihat Bagian V,Bab 37).

Jika model arsitektur baru perlu dikembangkan untuk memenuhi perhatian pemangku kepentingan, gunakan model yang diidentifikasi dalam Langkah 1 sebagai panduan untuk membuat konten arsitektur baru untuk menjelaskan Arsitektur Target.

### 10.3.4 Lakukan Analisis Kesenjangan
Verifikasi model arsitektur untuk konsistensi dan akurasi internal:
* Lakukan analisis trade-off untuk menyelesaikan konflik (jika ada) di antara pandangan yang berbeda
* Validasi bahwa model mendukung prinsip, tujuan, dan kendala
* Catat perubahan pada sudut pandang yang direpresentasikan dalam model yang dipilih dari Repositori Arsitektur, dan dokumen
* Uji model arsitektur untuk kelengkapan terhadap persyaratan

Identifikasi kesenjangan antara garis dasar dan target, dengan menggunakan teknik analisis kesenjangan seperti yang dijelaskan pada Bagian III,Bab 23.

### 10.3.5 Mendefinisikan Kandidat Roadmap Komponen
Setelah pembuatan Baseline Architecture, Target Architecture, dan gap analysis, sebuah roadmap aplikasi diperlukan untuk memprioritaskan aktivitas pada fase mendatang.

Peta jalan Arsitektur Aplikasi awal ini akan digunakan sebagai bahan baku untuk mendukung definisi yang lebih terperinci dari peta jalan lintas disiplin yang terkonsolidasi dalam fase Peluang & Solusi.

### 10.3.6 Menyelesaikan Dampak di Lanskap Arsitektur
Setelah Arsitektur Aplikasi selesai, perlu untuk memahami dampak atau implikasi yang lebih luas.

Pada tahap ini, artefak arsitektur lain dalam Lanskap Arsitektur harus diperiksa untuk mengidentifikasi

* Apakah Arsitektur Aplikasi ini berdampak pada arsitektur yang sudah ada sebelumnya?
* Apakah perubahan terbaru telah dilakukan yang berdampak pada Arsitektur Aplikasi?
* Apakah ada peluang untuk memanfaatkan pekerjaan dari Arsitektur Aplikasi ini di area lain dalam organisasi?
* Apakah Arsitektur Aplikasi ini berdampak pada proyek lain (termasuk yang direncanakan maupun yang sedang berjalan)?
* Apakah Arsitektur Aplikasi ini akan terpengaruh oleh proyek lain (termasuk yang direncanakan maupun yang sedang berjalan)?

### 10.3.7 Melakukan Tinjauan Pemangku Kepentingan Formal
Periksa motivasi asli untuk proyek arsitektur dan Pernyataan Pekerjaan Arsitektur terhadap Arsitektur Aplikasi yang diusulkan. Lakukan analisis dampak, untuk mengidentifikasi area mana pun di mana Arsitektur Bisnis dan Data (misalnya, praktik bisnis) mungkin perlu diubah untuk mengakomodasi perubahan dalam Arsitektur Aplikasi (misalnya, perubahan pada formulir atau prosedur, aplikasi, atau sistem basis data). Jika dampaknya signifikan, ini mungkin memerlukan peninjauan kembali Arsitektur Bisnis dan Data.

Identifikasi kendala apa pun pada Arsitektur Teknologi (terutama infrastruktur) yang akan dirancang.

### 10.3.8 Finalisasi Arsitektur Aplikasi
* Pilih standar untuk setiap blok penyusun, gunakan kembali sebanyak mungkin dari model referensi yang dipilih dari Repositori Arsitektur
* Sepenuhnya mendokumentasikan setiap blok bangunan
* Melakukan pemeriksaan silang akhir dari keseluruhan arsitektur terhadap persyaratan bisnis; mendokumentasikan alasan untuk keputusan blok bangunan dalam dokumen arsitektur
* Mendokumentasikan laporan ketertelusuran persyaratan akhir
* Dokumentasikan pemetaan akhir arsitektur dalam Architecture Repository; dari blok bangunan yang dipilih, identifikasi yang mungkin digunakan kembali, dan publikasikan melalui Repositori Arsitektur
* Finalisasi semua produk kerja, seperti analisis kesenjangan

### 10.3.9 Buat Dokumen Definisi Arsitektur
* Dokumentasikan alasan untuk membuat keputusan blok dalam Dokumen Definisi Arsitektur
* Siapkan bagian Arsitektur Aplikasi dari Dokumen Definisi Arsitektur; jika sesuai, gunakan laporan dan/atau grafik yang dihasilkan oleh alat pemodelan untuk mendemonstrasikan tampilan utama arsitektur; mengarahkan dokumen untuk ditinjau oleh pemangku kepentingan yang relevan, dan memasukkan umpan balik


## 10.4 Keluaran
Keluaran Fase C (Arsitektur Aplikasi) dapat mencakup, tetapi tidak terbatas pada:

1. Versi pengiriman fase Architecture Vision yang disempurnakan dan diperbarui, jika berlaku:
* — Pernyataan Karya Arsitektur (lihat Bagian IV,Bagian 32.2.20), diperbarui jika perlu 
* — Prinsip aplikasi yang divalidasi, atau prinsip aplikasi baru (jika dihasilkan di sini)

2. Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk: 
* — Arsitektur Aplikasi Baseline, Versi 1.0, jika sesuai
* — Arsitektur Aplikasi Target, Versi 1.0
* — Tampilan yang sesuai dengan sudut pandang yang dipilih, menangani masalah pemangku kepentingan utama

3. Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk persyaratan Arsitektur Aplikasi seperti:
* — Hasil analisis kesenjangan
* — Persyaratan interoperabilitas aplikasi
* — Persyaratan teknis yang relevan yang akan diterapkan pada evolusi siklus pengembangan arsitektur ini
* — Kendala pada Arsitektur Teknologi yang akan dirancang
* — Persyaratan bisnis yang diperbarui, jika sesuai
* — Persyaratan data yang diperbarui, jika sesuai

4. Komponen Arsitektur Aplikasi dari Roadmap Arsitektur (lihat Bagian IV,Bagian 32.2.7)
   Output dapat mencakup beberapa atau semua hal berikut:
6. Katalog
* — Katalog Portofolio Aplikasi
* — Katalog antarmuka

7. Matriks:
* — Matriks Aplikasi/Organisasi
* — Matriks Peran/Aplikasi
* — Matriks Aplikasi/Fungsi
* — Matriks Interaksi Aplikasi

8. Diagram
* — Diagram Komunikasi Aplikasi
* — Diagram Lokasi Aplikasi dan Pengguna
* — Diagram Kasus Penggunaan Aplikasi
* — Diagram Pengelolaan Perusahaan
* — Diagram Realisasi Proses/Aplikasi
* — Diagram Rekayasa Perangkat Lunak
* — Diagram Migrasi Aplikasi
* — Diagram Distribusi Perangkat Lunak

## 10.5 Pendekatan
### 10.5.1 Repositori Arsitektur
Sebagai bagian dari fase ini, tim arsitektur perlu mempertimbangkan sumber daya Arsitektur Aplikasi relevan apa yang tersedia di Repositori Arsitektur (lihat Bagian V,Bab 37).

Secara khusus:
1. Model bisnis umum yang relevan dengan sektor "vertikal" industri organisasi; Misalnya:
* — Grup Manajemen Objek (OMG) —www.omg.org— memiliki sejumlah Gugus Tugas Domain vertikal yang mengembangkan model perangkat lunak yang relevan dengan domain vertikal tertentu seperti Kesehatan, Transportasi, Keuangan, dll.
* — Grup Terbuka telah mengembangkan model referensi arsitektur aplikasi terperinci untuk segmen TI organisasi (Arsitektur Referensi IT4IT)
* — Forum TM —www.tmforum.org— telah mengembangkan model aplikasi terperinci yang relevan dengan industri Telekomunikasi

2. Model aplikasi yang relevan dengan fungsi bisnis tingkat tinggi yang umum, seperti perdagangan elektronik, manajemen rantai pasokan, dll.

Grup Terbuka memiliki Model Referensi untuk Infrastruktur Informasi Terintegrasi (III-RM) — lihat TOGAF®Panduan Seri: Model Referensi Infrastruktur Informasi Terintegrasi TOGAF (III-RM) — yang berfokus pada komponen dan layanan tingkat aplikasi yang diperlukan untuk menyediakan infrastruktur informasi terintegrasi.



***
# Bab 11
# Fase D: Arsitektur Teknologi
Bab ini menjelaskan pengembangan Arsitektur Teknologi untuk proyek arsitektur.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/fd1211a3-c67b-4e58-b02f-b81c354f27ee)
Tujuan Fase D: Arsitektur Teknologi


## 11.1 Tujuan (Objectives)
Tujuan Fase D adalah untuk:
* Mengembangkan Arsitektur Teknologi Target yang memungkinkan Visi Arsitektur, target bisnis, data, dan blok bangunan aplikasi disampaikan melalui komponen teknologi dan layanan teknologi, dengan cara yang membahas Pernyataan Kerja Arsitektur dan perhatian pemangku kepentingan
* Identifikasi calon komponen Roadmap Arsitektur berdasarkan kesenjangan antara Baseline dan Target Technology Architectures


## 11.2 Masukan
Bagian ini mendefinisikan input ke Fase D.

### 11.2.1 Bahan Referensi Eksternal untuk Perusahaan
* Bahan referensi arsitektur (lihat Bagian IV,Bagian 32.2.5)
* Informasi produk pada produk kandidat


### 11.2.2 Input Non-Arsitektural
* Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17)
* Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10)
* Rencana Komunikasi (lihat Bagian IV,Bagian 32.2.12)

### 11.2.3 Input Arsitektur
1. Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk :
* — Lingkup organisasi yang terkena dampak
* — Penilaian kematangan, kesenjangan, dan pendekatan resolusi
* — Peran dan tanggung jawab untuk tim arsitektur
* - Kendala pada pekerjaan arsitektur
* - Kebutuhan anggaran
* — Strategi tata kelola dan dukungan

2. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
* — Metode arsitektur yang disesuaikan
* — Konten arsitektur yang disesuaikan (kiriman dan artefak)
* — Alat yang dikonfigurasi dan digunakan

3. Prinsip-prinsip teknologi (lihat Bagian III,Bagian 20.6.4), jika ada
4. Pernyataan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.20)
5. Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8)
6. Repositori Arsitektur (lihat Bagian IV,Bagian 32.2.5), termasuk:
* - Blok bangunan yang dapat digunakan kembali
* — Model referensi yang tersedia untuk umum
* — Model referensi khusus organisasi
* - Standar organisasi

7. Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk: 
* — Arsitektur Bisnis Dasar, Versi 1.0 (detail)
* — Target Arsitektur Bisnis Versi 1.0 (detail)
* — Arsitektur Data Dasar, Versi 1.0 (detail)
* — Arsitektur Data Target, Versi 1.0 (detail)
* — Arsitektur Aplikasi Baseline, Versi 1.0 (detail)
* — Arsitektur Aplikasi Target, Versi 1.0 (detail)
* — Arsitektur Teknologi Dasar, Versi 0.1 (visi)
* — Arsitektur Teknologi Target, Versi 0.1 (visi)

8. Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk:
* — Hasil analisis kesenjangan (dari Arsitektur Bisnis, Data, dan Aplikasi)
* — Persyaratan teknis yang relevan dari fase sebelumnya

9. Komponen Arsitektur Bisnis, Data, dan Aplikasi dari Roadmap Arsitektur (lihat Bagian IV,Bagian 32.2.7)

## 11.3 Langkah
Tingkat detail yang dibahas dalam Fase D akan bergantung pada ruang lingkup dan tujuan dari upaya arsitektur secara keseluruhan.

Blok penyusun teknologi baru yang diperkenalkan sebagai bagian dari upaya ini perlu didefinisikan secara rinci selama Fase D. Blok penyusun teknologi yang ada yang akan didukung di lingkungan target mungkin perlu didefinisikan ulang di Fase D untuk memastikan interoperabilitas dan kesesuaian untuk tujuan dalam Arsitektur Teknologi khusus ini.

Urutan langkah-langkah dalam Fase D serta waktu dimulai dan diselesaikan secara formal harus disesuaikan dengan situasi yang dihadapi sesuai dengan Tata Kelola Arsitektur yang ditetapkan. Secara khusus, tentukan apakah dalam situasi ini tepat untuk melakukan pengembangan Baseline Description atau Target Architecture terlebih dahulu, seperti yang dijelaskan pada Bagian III,Bab 18.

Semua aktivitas yang telah dimulai dalam langkah-langkah ini harus ditutup selama langkah Finalisasi Arsitektur Teknologi (lihatBagian 11.3.8). Dokumentasi yang dihasilkan dari langkah-langkah ini harus dipublikasikan secara formal dalam langkah Buat Dokumen Definisi Arsitektur (lihatBagian 11.3.9).

Langkah-langkah dalam Fase D adalah sebagai berikut:
* Pilih model referensi, sudut pandang, dan alat (melihat Bagian 11.3.1)
* Mengembangkan Deskripsi Arsitektur Teknologi Baseline (lihat Bagian 11.3.2)
* Mengembangkan Deskripsi Arsitektur Teknologi Target (lihat Bagian 11.3.3)
* Lakukan analisis kesenjangan (lihat Bagian 11.3.4)
* Tentukan kandidat komponen roadmap (lihat Bagian 11.3.5)
* Selesaikan dampak di Lanskap Arsitektur (lihat Bagian 11.3.6)
* Lakukan tinjauan pemangku kepentingan formal (lihat Bagian 11.3.7)
* Finalisasi Arsitektur Teknologi (lihat Bagian 11.3.8)
* Buat Dokumen Definisi Arsitektur (lihat Bagian 11.3.9)

### 11.3.1 Memilih Model Referensi, Sudut Pandang, dan Alat
Meninjau dan memvalidasi serangkaian prinsip teknologi. Ini biasanya akan menjadi bagian dari seperangkat Prinsip Arsitektur yang menyeluruh. Panduan untuk mengembangkan dan menerapkan prinsip, dan kumpulan contoh prinsip teknologi, diberikan di Bagian III,Bab 20.

Pilih sumber daya Arsitektur Teknologi yang relevan (model referensi, pola, dll.) dari Repositori Arsitektur (lihat Bagian V,Bab 37, di halaman 391), berdasarkan penggerak bisnis, pemangku kepentingan, dan kepedulian mereka.

Pilih sudut pandang Arsitektur Teknologi yang relevan yang akan memungkinkan arsitek untuk menunjukkan bagaimana perhatian pemangku kepentingan ditangani dalam Arsitektur Teknologi.

Identifikasi alat dan teknik yang sesuai untuk digunakan untuk pengambilan, pemodelan, dan analisis, terkait dengan sudut pandang yang dipilih. Bergantung pada tingkat kecanggihan yang diperlukan, ini mungkin terdiri dari dokumen dan spreadsheet sederhana, atau alat dan teknik pemodelan yang lebih canggih.

#### 11.3.1.1 Menentukan Keseluruhan Proses Pemodelan
Untuk setiap sudut pandang, pilih model yang diperlukan untuk mendukung tampilan spesifik yang diperlukan, dengan menggunakan alat atau metode yang dipilih. Pastikan bahwa semua kekhawatiran pemangku kepentingan tercakup. Jika tidak, buat model baru untuk mengatasinya, atau tingkatkan model yang sudah ada (lihat di atas).

Proses untuk mengembangkan Arsitektur Teknologi menggabungkan langkah-langkah berikut:
1. Menentukan taksonomi layanan teknologi dan komponen teknologi logis (termasuk standar)
2. Identifikasi lokasi yang relevan di mana teknologi diterapkan
3. Melakukan inventarisasi fisik teknologi yang dikerahkan dan abstrak hingga sesuai dengan taksonomi
4. Lihatlah persyaratan aplikasi dan bisnis untuk teknologi
5. Apakah teknologi yang ada cocok untuk tujuan memenuhi persyaratan baru (yaitu, apakah memenuhi persyaratan fungsional dan non-fungsional)?
* Perbaiki taksonomi
* Pemilihan produk (termasuk produk dependen)

6. Tentukan konfigurasi teknologi yang dipilih
7. Tentukan dampak
* Ukuran dan biaya
* Perencanaan kapasitas
* Dampak instalasi/tata kelola/migrasi

Pada fase awal ADM, keputusan tertentu yang dibuat seputar granularitas layanan dan batasan layanan akan berimplikasi pada komponen teknologi dan layanan teknologi. Area di mana Arsitektur Teknologi mungkin terpengaruh akan mencakup hal-hal berikut:

* **Pertunjukan**: perincian layanan akan berdampak pada persyaratan layanan teknologi

Layanan berbutir kasar berisi beberapa unit fungsionalitas dengan persyaratan non-fungsional yang bervariasi, sehingga kinerja platform harus dipertimbangkan. Selain itu, layanan berbutir kasar terkadang dapat berisi lebih banyak informasi daripada yang sebenarnya dibutuhkan oleh sistem yang meminta.

* **Pemeliharaan**: jika perincian layanan terlalu kasar, maka memperkenalkan perubahan pada layanan tersebut menjadi sulit dan berdampak pada pemeliharaan layanan dan platform tempat pengirimannya

* **Lokasi dan Latensi**: layanan mungkin berinteraksi satu sama lain melalui tautan jarak jauh dan komunikasi antar layanan akan memiliki latensi bawaan
Menggambar batas layanan dan menetapkan perincian layanan harus mempertimbangkan dampak platform/lokasi dari komunikasi antar layanan ini.

* **Ketersediaan**: pemanggilan layanan tunduk pada kegagalan jaringan dan/atau layanan
Jadi ketersediaan komunikasi yang tinggi merupakan pertimbangan penting selama dekomposisi layanan dan menentukan perincian layanan

Proses pemilihan produk dapat terjadi dalam fase Arsitektur Teknologi di mana produk yang ada digunakan kembali, kapasitas tambahan ditambahkan, atau keputusan pemilihan produk menjadi kendala selama inisiasi proyek.

Jika pemilihan produk menyimpang dari standar yang ada, melibatkan upaya yang signifikan, atau berdampak luas, aktivitas ini harus ditandai sebagai peluang dan ditangani melalui fase Peluang & Solusi.


#### 11.3.1.2 Mengidentifikasi Katalog Blok Bangunan Teknologi yang Diperlukan
Katalog adalah inventaris aset inti bisnis. Katalog bersifat hierarkis dan menangkap komposisi entitas metamodel dan juga dekomposisi di seluruh entitas model terkait (misalnya, layanan teknologi→komponen teknologi logis→komponen teknologi fisik).

Katalog membentuk bahan mentah untuk pengembangan matriks dan diagram dan juga bertindak sebagai sumber utama untuk mengelola bisnis dan kapabilitas TI.

Arsitektur Teknologi harus membuat katalog teknologi sebagai berikut:
* Berdasarkan katalog teknologi yang ada dan analisis aplikasi yang dilakukan pada fase Arsitektur Aplikasi, kumpulkan daftar produk yang digunakan
* Jika persyaratan yang diidentifikasi dalam Arsitektur Aplikasi tidak dipenuhi oleh produk yang ada, perpanjang daftar produk dengan memeriksa produk yang tersedia di pasar yang menyediakan fungsionalitas dan memenuhi standar yang diperlukan
* Mengklasifikasikan produk terhadap taksonomi yang dipilih jika sesuai, memperluas model seperlunya agar sesuai dengan klasifikasi produk teknologi yang digunakan
* Jika standar teknologi saat ini ada, terapkan ini ke katalog komponen teknologi untuk mendapatkan pandangan dasar tentang kepatuhan terhadap standar teknologi

Katalog berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Teknologi:
* Standar teknologi
* Portofolio teknologi

Struktur katalog didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

#### 11.3.1.3 Mengidentifikasi Matriks yang Diperlukan
Matriks menunjukkan hubungan inti antara entitas model terkait.
Matriks membentuk bahan mentah untuk pengembangan diagram dan juga bertindak sebagai sumber utama untuk penilaian dampak.
Matriks berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Teknologi:
* Matriks Aplikasi/Teknologi

#### 11.3.1.4 Identifikasi Diagram yang Diperlukan
Diagram menyajikan informasi Arsitektur Teknologi dari sekumpulan perspektif (sudut pandang) yang berbeda sesuai dengan kebutuhan pemangku kepentingan.

Aktivitas ini menyediakan tautan antara persyaratan platform dan persyaratan hosting, karena satu aplikasi mungkin perlu ditempatkan secara fisik di beberapa lingkungan untuk mendukung akses lokal, siklus hidup pengembangan, dan persyaratan hosting.

Untuk aplikasi dasar utama atau platform aplikasi (di mana beberapa aplikasi dihosting di tumpukan infrastruktur yang sama), buat diagram tumpukan yang menunjukkan bagaimana perangkat keras, sistem operasi, infrastruktur perangkat lunak, dan paket aplikasi digabungkan.

Jika sesuai, perluas diagram Arsitektur Aplikasi distribusi perangkat lunak untuk menunjukkan bagaimana aplikasi memetakan ke platform teknologi.

Untuk setiap lingkungan, buat diagram logis infrastruktur perangkat keras dan perangkat lunak yang menunjukkan konten lingkungan dan komunikasi logis antar komponen. Jika tersedia, kumpulkan informasi kapasitas pada infrastruktur yang dikerahkan.

Untuk setiap lingkungan, buatlah diagram fisik dari infrastruktur komunikasi, seperti router, switch, firewall, dan link jaringan. Jika tersedia, kumpulkan informasi kapasitas pada infrastruktur komunikasi.

Diagram berikut harus dipertimbangkan untuk pengembangan dalam Arsitektur Teknologi:
* Diagram Lingkungan dan Lokasi
* Diagram Dekomposisi Platform
* Diagram pemrosesan
* Diagram Komputasi Jaringan/Perangkat Keras
* Diagram Jaringan dan Komunikasi

Struktur diagram didasarkan pada atribut entitas metamodel, sebagaimana didefinisikan dalam Bagian IV,Bab 30.

#### 11.3.1.5 Mengidentifikasi Jenis Persyaratan yang Dipungut
Setelah katalog, matriks, dan diagram Arsitektur Teknologi telah dikembangkan, pemodelan arsitektur diselesaikan dengan memformalkan persyaratan yang berfokus pada teknologi untuk mengimplementasikan Arsitektur Target.

Persyaratan ini mungkin:
* Berkaitan dengan domain teknologi
* Berikan panduan terperinci untuk direfleksikan selama desain dan implementasi untuk memastikan bahwa solusi memenuhi persyaratan arsitektur asli

Dalam langkah ini, arsitek harus mengidentifikasi persyaratan yang harus dipenuhi oleh arsitektur (lihatBagian 16.5.2).

#### 11.3.1.6 Pilih Layanan
Portofolio layanan adalah kombinasi layanan dasar dari kategori layanan dalam taksonomi yang ditentukan yang tidak bertentangan. Kombinasi layanan diuji lagi untuk memastikan dukungan untuk aplikasi. Ini adalah prasyarat untuk langkah selanjutnya dalam mendefinisikan arsitektur sepenuhnya.

Persyaratan yang diidentifikasi sebelumnya dapat memberikan informasi lebih rinci tentang:

* Persyaratan untuk elemen khusus organisasi atau keputusan yang sudah ada sebelumnya (sebagaimana berlaku)
* Elemen organisasi yang sudah ada dan tidak berubah (sebagaimana berlaku)
* Kendala lingkungan eksternal yang diwariskan

Jika persyaratan menuntut definisi layanan khusus yang tidak teridentifikasi dalam standar TOGAF, pertimbangan harus diberikan untuk bagaimana ini dapat diganti jika layanan standar tersedia di masa mendatang.

Untuk setiap blok penyusun, bangun portofolio deskripsi layanan sebagai kumpulan layanan yang tidak bertentangan. Serangkaian layanan harus diuji untuk memastikan bahwa fungsionalitas yang disediakan memenuhi persyaratan aplikasi.



### 11.3.2 Mengembangkan Deskripsi Arsitektur Teknologi Baseline
Mengembangkan Deskripsi Dasar dari Arsitektur Teknologi yang ada, untuk mendukung Arsitektur Teknologi Sasaran. Cakupan dan tingkat detail yang akan didefinisikan akan tergantung pada sejauh mana komponen teknologi yang ada kemungkinan akan dibawa ke Arsitektur Teknologi Target, dan pada apakah ada deskripsi arsitektur, seperti yang dijelaskan dalamBagian 11.5.

Identifikasi blok bangunan Arsitektur Teknologi yang relevan, menggambar artefak apa pun yang disimpan di Gudang Arsitektur. Jika tidak ada apa pun dalam Repositori Arsitektur, tentukan setiap aplikasi sesuai dengan katalog Portofolio Teknologi (lihat Bagian IV,Bab 30).

Mulailah dengan mengubah deskripsi lingkungan yang ada ke dalam taksonomi organisasi layanan teknologi dan komponen teknologi (misalnya TOGAF TRM). Ini akan memungkinkan tim mengembangkan arsitektur untuk mendapatkan pengalaman dan pemahaman tentang taksonomi. Tim mungkin dapat memanfaatkan definisi arsitektural sebelumnya, tetapi diasumsikan bahwa beberapa adaptasi mungkin diperlukan untuk mencocokkan teknik definisi arsitektural yang dijelaskan sebagai bagian dari proses ini. Tugas penting lainnya adalah menetapkan daftar pertanyaan kunci yang nantinya dapat digunakan dalam proses pengembangan untuk mengukur keefektifan arsitektur baru.

Jika model arsitektur baru perlu dikembangkan untuk memenuhi kepentingan pemangku kepentingan, gunakan model yang diidentifikasi dalam Langkah 1 sebagai panduan untuk membuat konten arsitektur baru untuk menjelaskan Arsitektur Baseline.

### 11.3.3 Mengembangkan Deskripsi Arsitektur Teknologi Sasaran
Mengembangkan Deskripsi Target untuk Arsitektur Teknologi, sejauh yang diperlukan untuk mendukung Visi Arsitektur, Arsitektur Target Bisnis, dan Arsitektur Sistem Informasi Target. Lingkup dan tingkat detail yang akan ditentukan akan bergantung pada relevansi elemen teknologi untuk mencapai Arsitektur Target, dan pada apakah ada deskripsi arsitektur. Sedapat mungkin, identifikasi blok bangunan Arsitektur Teknologi yang relevan, dengan menggambar di Repositori Arsitektur (lihat Bagian V,Bab 37).

Proses kunci dalam pembuatan model arsitektur yang luas dari sistem target adalah konseptualisasi blok bangunan. Architecture Building Blocks (ABBs) menjelaskan fungsionalitas dan bagaimana penerapannya tanpa detail yang diperkenalkan oleh konfigurasi atau desain detail. Metode mendefinisikan blok bangunan, bersama dengan beberapa pedoman umum penggunaannya dalam membuat model arsitektur, dijelaskan di Bagian IV,Bagian 33.3.

Jika model arsitektur baru perlu dikembangkan untuk memenuhi perhatian pemangku kepentingan, gunakan model yang diidentifikasi dalam Langkah 1 sebagai panduan untuk membuat konten arsitektur baru untuk menjelaskan Arsitektur Target.

### 11.3.4 Lakukan Analisis Kesenjangan
Verifikasi model arsitektur untuk konsistensi dan akurasi internal:
* Lakukan analisis trade-off untuk menyelesaikan konflik (jika ada) di antara pandangan yang berbeda
* Validasi bahwa model mendukung prinsip, tujuan, dan kendala
* Catat perubahan pada sudut pandang yang direpresentasikan dalam model yang dipilih dari Repositori Arsitektur, dan dokumen
* Uji model arsitektur untuk kelengkapan terhadap persyaratan

Identifikasi kesenjangan antara garis dasar dan target, dengan menggunakan teknik analisis kesenjangan seperti yang dijelaskan pada Bagian III,Bab 23.

### 11.3.5 Mendefinisikan Kandidat Roadmap Komponen
Menyusul pembuatan Baseline Architecture, Target Architecture, dan gap analysis, Technology Roadmap diperlukan untuk memprioritaskan kegiatan pada fase mendatang.

Roadmap Arsitektur Teknologi awal ini akan digunakan sebagai bahan baku untuk mendukung definisi yang lebih rinci dari roadmap lintas disiplin yang terkonsolidasi dalam fase Peluang & Solusi.

### 11.3.6 Menyelesaikan Dampak di Lanskap Arsitektur
Setelah Arsitektur Teknologi selesai, perlu untuk memahami dampak atau implikasi yang lebih luas.
Pada tahap ini, artefak arsitektur lain dalam Lanskap Arsitektur harus diperiksa untuk mengidentifikasi:
* Apakah Arsitektur Teknologi ini berdampak pada arsitektur yang sudah ada sebelumnya?
* Apakah perubahan terbaru telah dilakukan yang berdampak pada Arsitektur Teknologi?
* Apakah ada peluang untuk memanfaatkan pekerjaan dari Arsitektur Teknologi ini di area lain dalam organisasi?
* Apakah Arsitektur Teknologi ini berdampak pada proyek lain (termasuk yang direncanakan maupun yang sedang berjalan)?
* Apakah Arsitektur Teknologi ini akan terpengaruh oleh proyek lain (termasuk yang direncanakan maupun yang sedang berjalan)?

### 11.3.7 Melakukan Tinjauan Pemangku Kepentingan Formal
Periksa motivasi asli untuk proyek arsitektur dan Pernyataan Pekerjaan Arsitektur terhadap Arsitektur Teknologi yang diusulkan, tanyakan apakah cocok untuk tujuan mendukung pekerjaan selanjutnya di domain arsitektur lainnya. Sempurnakan Arsitektur Teknologi yang diusulkan hanya jika diperlukan.

### 11.3.8 Finalisasi Arsitektur Teknologi
* Pilih standar untuk setiap blok penyusun, gunakan kembali sebanyak mungkin dari model referensi yang dipilih dari Repositori Arsitektur
* Sepenuhnya mendokumentasikan setiap blok bangunan
* Melakukan pemeriksaan silang akhir dari keseluruhan arsitektur terhadap tujuan bisnis; mendokumentasikan alasan untuk keputusan blok bangunan dalam dokumen arsitektur
* Mendokumentasikan laporan ketertelusuran persyaratan akhir
* Dokumentasikan pemetaan akhir arsitektur dalam Architecture Repository; dari blok bangunan yang dipilih, identifikasi yang mungkin digunakan kembali (praktik kerja, peran, hubungan bisnis, deskripsi pekerjaan, dll.), dan publikasikan melalui Repositori Arsitektur
* Finalisasi semua produk kerja, seperti analisis kesenjangan


### 11.3.9 Buat Dokumen Definisi Arsitektur
Dokumentasikan alasan untuk membuat keputusan blok dalam Dokumen Definisi Arsitektur.
Persiapkan bagian teknologi dari Dokumen Definisi Arsitektur, yang terdiri dari beberapa atau semua:

* Fungsionalitas dan atribut mendasar — ​​semantik, tidak ambigu termasuk kemampuan keamanan dan pengelolaan
* Blok penyusun yang bergantung dengan fungsionalitas yang diperlukan dan antarmuka bernama
* Antarmuka — set yang dipilih, disediakan (API, format data, protokol, antarmuka perangkat keras, standar)
* Petakan ke entitas dan kebijakan bisnis/organisasi

Jika sesuai, gunakan laporan dan/atau grafik yang dihasilkan oleh alat pemodelan untuk mendemonstrasikan tampilan utama arsitektur. Rutekan dokumen untuk ditinjau oleh pemangku kepentingan terkait, dan gabungkan umpan balik.

## 11.4 Keluaran
Keluaran Fase D dapat mencakup, tetapi tidak terbatas pada:
1. Versi pengiriman fase Architecture Vision yang disempurnakan dan diperbarui, jika berlaku:
* — Pernyataan Karya Arsitektur (lihat Bagian IV,Bagian 32.2.20), diperbarui jika perlu 
* — Prinsip teknologi yang divalidasi, atau prinsip teknologi baru (jika dihasilkan di sini)

2. Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk: 
* — Arsitektur Teknologi Target, Versi 1.0 (detail), termasuk:
> *  Komponen Teknologi dan hubungannya dengan sistem informasi
> *  Platform teknologi dan penguraiannya, menunjukkan kombinasi teknologi yang diperlukan untuk mewujudkan "tumpukan" teknologi tertentu
> *  Lingkungan dan lokasi — pengelompokan teknologi yang diperlukan ke dalam lingkungan komputasi (misalnya, pengembangan, produksi)
> *  Beban pemrosesan yang diharapkan dan distribusi beban di seluruh komponen teknologi
> *  Komunikasi fisik (jaringan).
> *  Spesifikasi perangkat keras dan jaringan
* — Arsitektur Teknologi Dasar, Versi 1.0 (terperinci), jika sesuai 
* — Tampilan yang sesuai dengan sudut pandang yang dipilih yang menangani masalah 
     pemangku kepentingan utama

3. Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk persyaratan Arsitektur Teknologi seperti:
4. Komponen Arsitektur Teknologi dari Roadmap Arsitektur (lihat Bagian IV,Bagian 32.2.7)

Output dapat mencakup beberapa atau semua hal berikut:
5. Katalog:
* — Katalog Standar Teknologi
* — Katalog Portofolio Teknologi

6. Matriks:
* — Matriks Aplikasi/Teknologi

7. Diagram:
* — Diagram Lingkungan dan Lokasi
* — Diagram Dekomposisi Platform
* — Diagram pemrosesan
* — Diagram Komputasi Jaringan/Perangkat Keras
* — Diagram Jaringan dan Komunikasi

## 11.5 Pendekatan
### 11.5.1 Teknologi Baru

Evolusi teknologi baru merupakan pendorong utama perubahan dalam perusahaan yang mencari cara baru yang inovatif dalam mengoperasikan dan meningkatkan bisnis mereka. Arsitektur Teknologi perlu menangkap peluang transformasi yang tersedia bagi perusahaan melalui adopsi teknologi baru.

Sementara Arsitektur Perusahaan dipimpin oleh badan usaha, penggerak perubahan sering ditemukan dalam kemampuan teknologi yang terus berkembang. Semakin banyak inovasi digital yang menjangkau pasar, pemangku kepentingan perlu mengantisipasi dan terbuka terhadap perubahan yang didorong oleh teknologi. Bagian dari Transformasi Digital muncul karena konvergensi kemampuan telekomunikasi dan komputer yang telah membuka cara baru dalam mengimplementasikan infrastruktur.

Metode pengembangan solusi juga berkembang untuk menantang metode pengembangan tradisional dan memberikan tekanan pada layanan bersama dan manfaat penggunaan umum dari pendekatan Arsitektur Perusahaan tradisional. Namun tanpa pendekatan Arsitektur Perusahaan yang kuat, adopsi cepat dari perubahan teknologi akan menyebabkan diskontinuitas di seluruh perusahaan.

Fleksibilitas TOGAF ADM memungkinkan perubahan teknologi menjadi pendorong dan sumber daya strategis daripada penerima Permintaan Perubahan. Akibatnya, Arsitektur Teknologi dapat mendorong kemampuan bisnis dan menanggapi persyaratan sistem informasi pada saat yang bersamaan.

### 11.5.2 Repositori Arsitektur
1. Layanan TI yang ada seperti yang didokumentasikan dalam repositori TI atau katalog layanan TI
2. Model referensi teknis yang diadopsi, jika ada
3. Model teknologi umum yang relevan dengan sektor "vertikal" industri organisasi; Misalnya:
* Forum TM —www.tmforum.org— telah mengembangkan model teknologi terperinci yang relevan dengan industri Telekomunikasi
4. Model teknologi yang relevan dengan Arsitektur Sistem Umum
* Grup Terbuka memiliki Model Referensi untuk Infrastruktur Informasi Terintegrasi (III-RM) — lihat TOGAF®Panduan Seri: Model Referensi Infrastruktur Informasi Terintegrasi TOGAF (III-RM) — yang berfokus pada komponen tingkat aplikasi dan layanan dasar yang diperlukan untuk menyediakan infrastruktur informasi terintegrasi

***
# Bab 12
# Fase E: Peluang & Solusi (Opportunities & Solutions)
Bab ini menjelaskan proses mengidentifikasi sarana penyampaian (proyek, program, atau portofolio) yang secara efektif menyampaikan Arsitektur Target yang diidentifikasi pada fase sebelumnya.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/1ffc8ac7-90a9-4e62-8be5-320e5ab5c673)

## 12.1 Tujuan
Tujuan Fase E adalah untuk:
* Hasilkan versi lengkap awal dari Architecture Roadmap, berdasarkan analisis kesenjangan dan calon komponen Architecture Roadmap dari Fase B, C, dan D
* Tentukan apakah pendekatan inkremental diperlukan, dan jika demikian identifikasi Arsitektur Transisi yang akan memberikan nilai bisnis berkelanjutan
* Tentukan blok bangunan solusi keseluruhan untuk menyelesaikan Arsitektur Target berdasarkan pada Blok Bangunan Arsitektur ( Architecture Building Blocks ) (ABBs)

## 12.2 Masukan
Bagian ini mendefinisikan input ke Fase E.

### 12.2.1 Bahan Referensi Eksternal untuk Perusahaan
* Bahan referensi arsitektur (lihat Bagian IV,Bagian 32.2.5)
* Informasi produk

### 12.2.2 Input Non-Arsitektural
* Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17)
* Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10)
* Rencana Komunikasi (lihat Bagian IV,Bagian 32.2.12)
* Metodologi perencanaan

### 12.2.3 Input Arsitektur
1. Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk:
* Lingkup organisasi yang terkena dampak
* Penilaian kematangan, kesenjangan, dan pendekatan resolusi
* Peran dan tanggung jawab untuk tim arsitektur
* Kendala pada pekerjaan arsitektur
* Kebutuhan anggaran
* Strategi tata kelola dan dukungan

2. Model tata kelola dan kerangka kerja untuk:
* Perencanaan Bisnis Perusahaan
* Arsitektur Perusahaan
* Portofolio, Program, Manajemen Proyek
* Pengembangan / Rekayasa Sistem
* Operasi (Layanan)

3. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
* Metode arsitektur yang disesuaikan
* Konten arsitektur yang disesuaikan (kiriman dan artefak)
* Alat yang dikonfigurasi dan digunakan

4. Pernyataan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.20)
5. Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8)
6. Repositori Arsitektur (lihat Bagian IV,Bagian 32.2.5), termasuk:
* Blok bangunan yang dapat digunakan kembali
* Model referensi yang tersedia untuk umum
* Model referensi khusus organisasi
* Standar organisasi

7. Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk: 
* Arsitektur Bisnis Dasar, Versi 1.0 (detail)
* Arsitektur Bisnis Target, Versi 1.0 (detail)
* Arsitektur Data Dasar, Versi 1.0 (detail)
* Arsitektur Data Target, Versi 1.0 (detail)
* Arsitektur Aplikasi Baseline, Versi 1.0 (detail)
* Arsitektur Aplikasi Target, Versi 1.0 (detail)
* Arsitektur Teknologi Dasar, Versi 1.0 (detail)
* Arsitektur Teknologi Target, Versi 1.0 (detail)

8. Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk: 
* Persyaratan arsitektur
* Hasil analisis kesenjangan (dari Bisnis, Data, Aplikasi, dan Arsitektur Teknologi) 
* Persyaratan Manajemen Layanan TI

9. Ubah Permintaan untuk program dan proyek bisnis yang ada (lihat Bagian IV,Bagian 32.2.11)
10. Komponen Peta Jalan Arsitektur Kandidat dari Fase B, C, dan D

## 12.3 Langkah
Tingkat detail yang dibahas dalam Fase E akan bergantung pada ruang lingkup dan tujuan dari upaya arsitektur secara keseluruhan.

Urutan langkah-langkah dalam Fase E serta waktu dimulai dan diselesaikan secara formal harus disesuaikan dengan situasi yang ada sesuai dengan Tata Kelola Arsitektur yang ditetapkan.

Semua aktivitas yang telah dimulai dalam langkah-langkah ini harus ditutup selama langkah Buat Peta Jalan Arsitektur & Implementasi dan Rencana Migrasi (lihatBagian 12.3.11).

Langkah-langkah dalam Fase E adalah sebagai berikut:
* Tentukan/konfirmasi atribut kunci perubahan perusahaan (lihat Bagian 12.3.1)
* Tentukan kendala bisnis untuk implementasi (lihat Bagian 12.3.2)
* Tinjau dan konsolidasi hasil analisis kesenjangan dari Fase B ke D (lihat Bagian 12.3.3)
* Tinjau persyaratan terkonsolidasi di seluruh fungsi bisnis terkait (lihat Bagian 12.3.4)
* Mengkonsolidasikan dan merekonsiliasi persyaratan interoperabilitas (lihat Bagian 12.3.5)
* Perbaiki dan validasikan dependensi (lihat Bagian 12.3.6)
* Konfirmasikan kesiapan dan risiko untuk transformasi bisnis (lihat Bagian 12.3.7)
* Merumuskan Implementasi dan Strategi Migrasi (lihat Bagian 12.3.8)
* Identifikasi dan kelompokkan paket pekerjaan utama (lihat Bagian 12.3.9)
* Identifikasi Arsitektur Transisi (lihat Bagian 12.3.10)
* Buat Peta Jalan Arsitektur & Implementasi dan Rencana Migrasi (lihat Bagian 12.3.11)


### 12.3.1 Menentukan/Konfirmasi Atribut Utama Perubahan Perusahaan
Langkah ini menentukan bagaimana Enterprise Architecture dapat diimplementasikan dengan baik untuk memanfaatkan budaya bisnis organisasi. Ini harus mencakup pembuatan matriks Penilai Faktor Implementasi dan Pengurangan (lihat Bagian III,Bagian 24.1) untuk melayani sebagai repositori untuk implementasi arsitektur dan keputusan migrasi. Langkah tersebut juga mencakup penilaian kemampuan transisi unit organisasi yang terlibat (termasuk budaya dan kemampuan), dan penilaian perusahaan (termasuk budaya dan keahlian).

Faktor-faktor yang dihasilkan dari penilaian harus didokumentasikan dalam matriks Penilai Faktor Pelaksanaan dan Pengurangan. Untuk organisasi di mana Enterprise Architecture mapan, langkah ini bisa sederhana, tetapi matriks harus dibentuk sehingga dapat digunakan sebagai arsip dan catatan keputusan yang diambi

### 12.3.2 Menentukan Kendala Bisnis untuk Implementasi
Identifikasi setiap penggerak bisnis yang akan membatasi urutan implementasi. Ini harus mencakup tinjauan bisnis dan rencana strategis, baik di tingkat perusahaan maupun lini bisnis, dan tinjauan Penilaian Kematangan Arsitektur Perusahaan.

12.3.3 Review dan Konsolidasi Hasil Analisis Kesenjangan dari Fase B ke D
Mengkonsolidasikan dan mengintegrasikan hasil analisis kesenjangan dari Arsitektur Bisnis, Sistem Informasi, dan Teknologi (dibuat dalam Fase B hingga D) dan menilai implikasinya sehubungan dengan solusi potensial dan saling ketergantungan. Ini harus dilakukan dengan membuat matriks Kesenjangan, Solusi, dan Ketergantungan Terkonsolidasi, seperti yang ditunjukkan pada Bagian III,Bagian 24.2, yang akan memungkinkan identifikasi Solution Building Blocks (SBB) yang berpotensi mengatasi satu atau beberapa celah dan ABB terkait.

Tinjau hasil analisis kesenjangan Fase B, C, dan D dan gabungkan dalam satu daftar. Kesenjangan harus dikonsolidasikan bersama dengan solusi potensial untuk kesenjangan dan ketergantungan. Teknik yang direkomendasikan untuk menentukan dependensi adalah dengan menggunakan kumpulan tampilan seperti
Matriks Interaksi Bisnis, matriks Entitas Data/Fungsi Bisnis, dan matriks Aplikasi/Fungsi untuk sepenuhnya menghubungkan elemen dari domain arsitektur yang berbeda.

Rasionalkan matriks Kesenjangan, Solusi, dan Ketergantungan Konsolidasi. Setelah semua kesenjangan telah didokumentasikan, atur ulang daftar kesenjangan dan tempatkan item serupa bersama-sama. Saat mengelompokkan kesenjangan, lihat matriks Penilaian dan Pengurangan Faktor Implementasi dan tinjau faktor implementasi. Setiap faktor tambahan harus ditambahkan ke matriks Penilaian Faktor Implementasi dan Pengurangan.

### 12.3.4 Meninjau Persyaratan Konsolidasi di Seluruh Fungsi Bisnis Terkait

Menilai persyaratan, kesenjangan, solusi, dan faktor untuk mengidentifikasi serangkaian persyaratan minimal yang integrasinya ke dalam paket kerja akan mengarah pada implementasi Arsitektur Target yang lebih efisien dan efektif di seluruh fungsi bisnis yang berpartisipasi dalam arsitektur. Perspektif fungsional ini mengarah pada kepuasan berbagai persyaratan melalui penyediaan solusi dan layanan bersama. Implikasi dari konsolidasi persyaratan sehubungan dengan komponen arsitektur dapat menjadi signifikan sehubungan dengan penyediaan sumber daya. Misalnya, beberapa persyaratan yang diajukan oleh beberapa lini bisnis dapat diselesaikan melalui penyediaan seperangkat Layanan Bisnis dan Layanan Sistem Informasi bersama dalam suatu paket pekerjaan atau proyek.

### 12.3.5 Konsolidasi dan Rekonsiliasi Persyaratan Interoperabilitas

Konsolidasikan persyaratan interoperabilitas yang diidentifikasi pada fase sebelumnya. Visi Arsitektur dan Arsitektur Sasaran, serta matriks Penilaian Faktor dan Pengurangan Implementasi dan matriks Kesenjangan, Solusi, dan Ketergantungan Konsolidasi, harus dikonsolidasikan dan ditinjau untuk mengidentifikasi kendala apa pun pada interoperabilitas yang diperlukan oleh rangkaian solusi potensial.

Hasil utama adalah untuk meminimalkan konflik interoperabilitas, atau untuk memastikan konflik tersebut ditangani dalam arsitektur. SBB yang digunakan kembali, produk Commercial Off-The-Shelf (COTS), dan penyedia layanan pihak ketiga biasanya menerapkan persyaratan interoperabilitas yang bertentangan. Setiap konflik tersebut harus ditangani dalam arsitektur, dan konflik harus dipertimbangkan di semua domain arsitektur (Bisnis, Aplikasi, Data, dan Teknologi).

Ada dua pendekatan dasar untuk konflik interoperabilitas; baik membuat blok penyusun yang mentransformasikan atau menerjemahkan antara blok penyusun yang berkonflik, atau membuat perubahan pada spesifikasi blok penyusun yang berkonflik.

### 12.3.6 Memperbaiki dan Memvalidasi Ketergantungan

Perbaiki dependensi awal, pastikan bahwa kendala apa pun pada Implementasi dan Rencana Migrasi teridentifikasi. Ada beberapa dependensi utama yang harus diperhitungkan, seperti dependensi pada implementasi Layanan Bisnis dan Layanan Sistem Informasi yang ada atau perubahannya. Ketergantungan harus digunakan untuk menentukan urutan implementasi dan mengidentifikasi koordinasi yang diperlukan. Sebuah studi tentang ketergantungan harus mengelompokkan kegiatan bersama, menciptakan dasar untuk proyek yang akan didirikan. Periksa proyek yang relevan dan lihat apakah peningkatan logis dari kiriman dapat diidentifikasi. Ketergantungan juga akan membantu mengidentifikasi kapan peningkatan yang teridentifikasi dapat dikirimkan. Setelah selesai, penilaian ketergantungan ini harus didokumentasikan sebagai bagian dari Peta Jalan Arsitektur dan semua Arsitektur Transisi yang diperlukan.

Mengatasi ketergantungan berfungsi sebagai dasar untuk sebagian besar perencanaan migrasi.

### 12.3.7 Konfirmasi Kesiapan dan Risiko untuk Transformasi Bisnis

Tinjau temuan Penilaian Kesiapan Transformasi Bisnis yang sebelumnya dilakukan di Fase A dan tentukan dampaknya terhadap Peta Jalan Arsitektur dan Strategi Implementasi dan Migrasi. Penting untuk mengidentifikasi, mengklasifikasikan, dan memitigasi risiko yang terkait dengan upaya transformasi. Risiko harus didokumentasikan dalam matriks Consolidated Gaps, Solutions, dan Dependencies.

### 12.3.8 Merumuskan Implementasi dan Strategi Migrasi

Membuat Implementasi Keseluruhan dan Strategi Migrasi yang akan memandu implementasi Arsitektur Target, dan menyusun Arsitektur Transisi apa pun. Kegiatan pertama adalah menentukan pendekatan strategis secara keseluruhan untuk mengimplementasikan solusi dan/atau mengeksploitasi peluang. Ada tiga pendekatan dasar sebagai berikut:

* Greenfield: implementasi yang benar-benar baru
* Revolusioner: perubahan radikal (yaitu, hidupkan, matikan)
* Evolusioner: strategi konvergensi, seperti berjalan paralel atau pendekatan bertahap untuk memperkenalkan kemampuan baru

Selanjutnya, tentukan pendekatan untuk keseluruhan arah strategis yang akan mengatasi dan memitigasi risiko yang teridentifikasi dalam matriks Kesenjangan, Solusi, dan Ketergantungan Konsolidasi. Metodologi implementasi yang paling umum adalah:

* Kemenangan cepat (snapshot)
* Target yang dapat dicapai
* Metode rantai nilai

Pendekatan ini dan dependensi yang teridentifikasi harus menjadi dasar pembuatan paket kerja. Kegiatan ini diakhiri dengan kesepakatan Implementasi dan Strategi Migrasi untuk perusahaan.

### 12.3.9 Mengidentifikasi dan Mengelompokkan Paket Pekerjaan Utama

Pemangku kepentingan utama, perencana, dan Arsitek Perusahaan harus menilai kemampuan bisnis yang hilang yang diidentifikasi dalam Visi Arsitektur dan Arsitektur Target.

Dengan menggunakan matriks Kesenjangan, Solusi, dan Ketergantungan Konsolidasi bersama dengan matriks Penilaian Faktor Implementasi dan Pengurangan, secara logis mengelompokkan berbagai aktivitas ke dalam paket kerja.

Isi kolom "Solusi" pada matriks Consolidated Gaps, Solutions, and Dependencies untuk merekomendasikan mekanisme solusi yang diusulkan. Tunjukkan untuk setiap kesenjangan/aktivitas apakah solusi harus berorientasi pada pengembangan baru, atau berdasarkan produk yang sudah ada, dan/atau menggunakan solusi yang dapat dibeli. Sistem yang ada dapat menyelesaikan persyaratan dengan peningkatan kecil. Untuk pengembangan baru, inilah saat yang tepat untuk menentukan apakah pekerjaan harus dilakukan sendiri atau melalui kontrak.

Klasifikasikan setiap sistem saat ini yang sedang dipertimbangkan sebagai:
* Mainstream: bagian dari sistem informasi masa depan
* Mengandung: diperkirakan akan diganti atau dimodifikasi dalam jangka waktu perencanaan (tiga tahun ke depan)
* Ganti: untuk diganti di cakrawala perencanaan

Mendukung paket kerja tingkat atas kemudian harus didekomposisi menjadi peningkatan untuk memberikan peningkatan kemampuan. Menganalisis dan menyempurnakan paket atau peningkatan pekerjaan ini sehubungan dengan masalah transformasi bisnis mereka dan pendekatan implementasi strategis. Terakhir, kelompokkan paket pekerjaan ke dalam portofolio dan proyek dalam portofolio, dengan mempertimbangkan ketergantungan dan pendekatan implementasi strategis.

### 12.3.10 Identifikasi Arsitektur Transisi
Jika ruang lingkup perubahan untuk mengimplementasikan Arsitektur Target memerlukan pendekatan inkremental, maka satu atau lebih Arsitektur Transisi mungkin diperlukan. Ini memberikan kemampuan untuk mengidentifikasi target yang jelas di sepanjang peta jalan untuk mewujudkan Arsitektur Target. Arsitektur Transisi harus memberikan nilai bisnis yang terukur. Rentang waktu antara Arsitektur Transisi yang berurutan tidak harus berdurasi seragam.

Pengembangan Arsitektur Transisi harus didasarkan pada pendekatan implementasi yang lebih disukai, matriks Kesenjangan Konsolidasi, Solusi, dan Ketergantungan, daftar proyek dan portofolio, serta kapasitas perusahaan untuk menciptakan dan menyerap perubahan.

Tentukan di mana aktivitas yang sulit, dan kecuali ada alasan kuat, implementasikan setelah aktivitas lain yang paling mudah memberikan kemampuan yang hilang.


### 12.3.11 Membuat Peta Jalan Arsitektur & Implementasi dan Rencana Migrasi

Mengkonsolidasikan paket kerja dan Arsitektur Transisi ke dalam Roadmap Arsitektur, Versi 0.1, yang menggambarkan garis waktu perkembangan dari Arsitektur Baseline ke Arsitektur Target. Garis waktu menginformasikan Rencana Implementasi dan Migrasi. Peta Jalan Arsitektur membingkai perencanaan migrasi di Fase F. Arsitektur Transisi yang Diidentifikasi dan paket kerja harus memiliki rangkaian hasil yang jelas. Roadmap Arsitektur harus menunjukkan bagaimana pemilihan dan garis waktu Arsitektur Transisi dan paket kerja mewujudkan Arsitektur Target.

Detail Peta Jalan Arsitektur, Versi 0.1 harus dinyatakan pada tingkat detail yang serupa dengan Dokumen Definisi Arsitektur yang dikembangkan di Fase B, C, dan D. Jika detail tambahan yang signifikan diperlukan sebelum implementasi, arsitektur kemungkinan akan beralih ke level yang berbeda . Lihat Bagian III,Bab 18DanBab 19untuk teknik mengelola iterasi dan berbagai tingkat detail.

Rencana Implementasi dan Migrasi harus menunjukkan aktivitas yang diperlukan untuk mewujudkan Roadmap Arsitektur. Implementasi dan Rencana Migrasi membentuk dasar dari perencanaan migrasi di Fase F. Detail Implementasi dan Rencana Migrasi, Versi 0.1 harus diselaraskan dengan detail Peta Jalan Arsitektur dan cukup untuk mengidentifikasi proyek yang diperlukan dan persyaratan sumber daya untuk diwujudkan peta jalan.

Saat membuat Rencana Implementasi dan Migrasi ada banyak pendekatan untuk dipertimbangkan, seperti urutan berbasis data, di mana sistem aplikasi yang membuat data diimplementasikan terlebih dahulu, kemudian aplikasi yang memproses data. Pemahaman yang jelas tentang dependensi dan siklus hidup SBB di tempat diperlukan untuk Rencana Implementasi dan Migrasi yang efektif.

Terakhir, perbarui Visi Arsitektur, Dokumen Definisi Arsitektur, dan Spesifikasi Persyaratan Arsitektur dengan hasil tambahan yang relevan dari fase ini.

## 12.4 Keluaran
Keluaran Fase E dapat mencakup, namun tidak terbatas pada:

1. Versi penyampaian fase Architecture Vision yang disempurnakan dan diperbarui, jika berlaku, termasuk:
* — Visi Arsitektur, termasuk definisi jenis dan derajat interoperabilitas 
* — Pernyataan Karya Arsitektur (lihat Bagian IV,Bagian 32.2.20), diperbarui jika perlu

2. Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk: 
* — Arsitektur Bisnis Dasar, Versi 1.0 diperbarui jika perlu
* — Arsitektur Bisnis Target, Versi 1.0 diperbarui jika perlu
* — Arsitektur Data Dasar, Versi 1.0 diperbarui jika perlu
* — Arsitektur Data Target, Versi 1.0 diperbarui jika perlu
* — Arsitektur Aplikasi Baseline, Versi 1.0 diperbarui jika perlu
* — Arsitektur Aplikasi Target, Versi 1.0 diperbarui jika perlu
* — Arsitektur Teknologi Dasar, Versi 1.0 diperbarui jika perlu
* — Arsitektur Teknologi Target, Versi 1.0 diperbarui jika perlu
* — Arsitektur Transisi, jumlah dan ruang lingkup yang diperlukan
* — Tampilan yang sesuai dengan sudut pandang yang dipilih yang menangani masalah pemangku kepentingan utama


3. Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk: — Penilaian Kesenjangan, Solusi, dan Ketergantungan Konsolidasi
4. Penilaian Kemampuan, meliputi:
* — Penilaian Kemampuan Bisnis
* — Penilaian Kemampuan TI

5. Roadmap Arsitektur (lihat Bagian IV,Bagian 32.2.7), termasuk:
* — Portofolio paket kerja:
> * Deskripsi paket kerja (nama, deskripsi, tujuan)
> * Persyaratan fungsional
> * Ketergantungan
> * Hubungan dengan peluang
> * Hubungan dengan Dokumen Definisi Arsitektur dan Spesifikasi Persyaratan Arsitektur
> * Hubungan dengan setiap peningkatan kemampuan
> * Nilai bisnis
> * Implementasi Penilaian Faktor dan Matriks Pengurangan
> * Dampak
* — Identifikasi Arsitektur Transisi, jika ada, termasuk:
* > Hubungan dengan Dokumen Definisi Arsitektur
* — Rekomendasi implementasi:
> * Kriteria ukuran efektivitas
> * Risiko dan masalah
> * Blok Penyusun Solusi (SBB)

6. Rencana Implementasi dan Migrasi, Versi 0.1, termasuk:
* — Implementasi dan Strategi Migrasi
7. Diagram:
* — Diagram Konteks Proyek
* — Diagram manfaat

## 12.5 Pendekatan (Approach)
Fase E berkonsentrasi pada bagaimana menyampaikan arsitektur. Ini memperhitungkan kumpulan kesenjangan yang lengkap antara Target dan Arsitektur Dasar di semua domain arsitektur, dan secara logis mengubah kelompok menjadi paket kerja dalam portofolio perusahaan. Ini adalah upaya untuk membangun peta jalan yang paling sesuai yang didasarkan pada persyaratan pemangku kepentingan, kesiapan transformasi bisnis perusahaan, peluang dan solusi yang teridentifikasi, dan kendala implementasi yang teridentifikasi. Kuncinya adalah fokus pada target akhir sambil mewujudkan nilai bisnis tambahan.

Fase E adalah langkah awal dalam pembuatan Rencana Implementasi dan Migrasi yang diselesaikan pada Fase F. Ini memberikan dasar untuk Rencana Implementasi dan Migrasi yang dipertimbangkan dengan baik yang diintegrasikan ke dalam portofolio perusahaan pada Fase F.

Empat konsep berikut adalah kunci untuk beralih dari pengembangan ke penyampaian Arsitektur Target:
* Peta Jalan Arsitektur
* Paket kerja
* Arsitektur Transisi
* Implementasi dan Rencana Migrasi

Roadmap Arsitektur mencantumkan paket kerja individu dalam garis waktu yang akan mewujudkan Arsitektur Target.

Setiap paket kerja mengidentifikasi kelompok perubahan logis yang diperlukan untuk mewujudkan Arsitektur Target.

Arsitektur Transisi menggambarkan perusahaan pada keadaan arsitektural yang signifikan antara Arsitektur Baseline dan Target. Arsitektur Transisi menyediakan Arsitektur Sasaran sementara di mana organisasi dapat berkumpul.

Rencana Implementasi dan Migrasi memberikan jadwal proyek yang akan mewujudkan Arsitektur Target.

***
# Bab 13
# Fase F: Perencanaan Migrasi (_Migration Planning_)
Bab ini membahas perencanaan migrasi; yaitu, bagaimana berpindah dari Baseline ke Arsitektur Target dengan menyelesaikan Rencana Implementasi dan Migrasi yang terperinci.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/2b971275-242e-48f9-909b-98b90a416f8b)
Gambar 13-1 Fase F: Perencanaan Migrasi

## 13.1 Tujuan

## 13.2 Masukan

### 13.2.1 Bahan Referensi Eksternal untuk Perusahaan
* Bahan referensi arsitektur (lihat Bagian IV,Bagian 32.2.5)

### 13.2.2 Input Non-Arsitektural
* Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17)
* Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10)
* Rencana Komunikasi (lihat Bagian IV,Bagian 32.2.12)

### 13.2.3 Input Arsitektur
1. Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk: 
* Lingkup organisasi yang terkena dampak
* Penilaian kematangan, kesenjangan, dan pendekatan resolusi
* Peran dan tanggung jawab untuk tim arsitektur
* Kendala pada pekerjaan arsitektur
* Kebutuhan anggaran
* Strategi tata kelola dan dukungan

2. Model tata kelola dan kerangka kerja untuk:
* Perencanaan Bisnis Perusahaan
* Arsitektur Perusahaan
* Portofolio, Program, Manajemen Proyek
* Pengembangan / Rekayasa Sistem
* Operasi (Layanan)

3. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
* Metode arsitektur yang disesuaikan
* Konten arsitektur yang disesuaikan (kiriman dan artefak)
* Alat yang dikonfigurasi dan digunakan

4. Pernyataan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.20)
5. Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8)
6. Repositori Arsitektur (lihat Bagian IV,Bagian 32.2.5), termasuk:
* Blok bangunan yang dapat digunakan kembali
* Model referensi yang tersedia untuk umum
* Model referensi khusus organisasi
* Standar organisasi
7. Draf Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3), termasuk: 
* Arsitektur Bisnis Dasar, Versi 1.0 (detail)
* Arsitektur Bisnis Target, Versi 1.0 (detail)
* Arsitektur Data Dasar, Versi 1.0 (detail)
* Arsitektur Data Target, Versi 1.0 (detail)
* Arsitektur Aplikasi Baseline, Versi 1.0 (detail)
* Arsitektur Aplikasi Target, Versi 1.0 (detail)
* Arsitektur Teknologi Dasar, Versi 1.0 (detail)
* Arsitektur Teknologi Target, Versi 1.0 (detail)
* Arsitektur Transisi, jika ada

8. Draf Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk: 
* Persyaratan arsitektur
* Hasil analisis kesenjangan (dari Bisnis, Data, Aplikasi, dan Arsitektur Teknologi)
* Persyaratan Manajemen Layanan TI
9. Ubah Permintaan untuk program dan proyek bisnis yang ada (lihat Bagian IV,Bagian 32.2.11)
10. Roadmap Arsitektur, Versi 0.1 (lihat Bagian IV,Bagian 32.2.7), termasuk:
* Identifikasi paket pekerjaan
* Identifikasi Arsitektur Transisi
* Implementasi Penilaian Faktor dan Matriks Pengurangan
11. Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10), termasuk:
* Penilaian Kemampuan Bisnis
* Penilaian Kemampuan TI
12. Implementasi dan Rencana Migrasi, Versi 0.1 (lihat Bagian IV,Bagian 32.2.14) termasuk Implementasi tingkat tinggi dan Strategi Migrasi

## 13.3 Langkah
Tingkat detail yang dibahas dalam Fase F akan bergantung pada ruang lingkup dan tujuan dari upaya arsitektur secara keseluruhan.

Urutan langkah-langkah dalam Fase F serta waktu dimulai dan diselesaikan secara formal harus disesuaikan dengan situasi yang dihadapi sesuai dengan Tata Kelola Arsitektur yang ditetapkan.

Semua aktivitas yang telah dimulai dalam langkah-langkah ini harus ditutup selama "Selesaikan siklus pengembangan arsitektur dan dokumentasikan langkah pembelajaran" (lihatBagian 13.3.7).

Langkah-langkah dalam Fase F adalah sebagai berikut:
* Konfirmasikan interaksi kerangka kerja manajemen untuk Implementasi dan Rencana Migrasi (lihatBagian 13.3.1)
* Tetapkan nilai bisnis untuk setiap paket pekerjaan (lihatBagian 13.3.2)
* Perkirakan kebutuhan sumber daya, waktu proyek, dan kendaraan ketersediaan/pengiriman (lihatBagian 13.3.3)
* Prioritaskan proyek migrasi melalui pelaksanaan penilaian biaya/manfaat dan validasi risiko (lihatBagian 13.3.4)
* Konfirmasi Roadmap Arsitektur dan perbarui Dokumen Definisi Arsitektur (lihatBagian 13.3.5)
* Lengkapi Rencana Implementasi dan Migrasi (lihatBagian 13.3.6)
* Selesaikan siklus pengembangan arsitektur dan dokumentasikan pelajaran yang didapat (lihatBagian 13.3.7)

### 13.3.1 Mengkonfirmasi Interaksi Kerangka Manajemen untuk Implementasi dan Rencana Migrasi

Langkah ini adalah tentang mengoordinasikan Rencana Implementasi dan Migrasi dengan kerangka kerja manajemen dalam organisasi. Biasanya ada empat kerangka kerja manajemen yang harus bekerja sama secara erat agar Implementasi dan Rencana Migrasi berhasil:

* **Perencanaan bisnis** yang memahami, mengarahkan, dan menyediakan sumber daya untuk semua aktivitas yang diperlukan untuk mencapai tujuan/hasil bisnis yang konkret
* **Arsitektur Perusahaan** yang menyusun dan memberi konteks pada semua aktivitas perusahaan yang memberikan hasil bisnis yang nyata terutama tetapi tidak secara eksklusif dalam domain TI
* **Manajemen Proyek/Portofolio** yang mengoordinasikan, merancang, dan membangun sistem bisnis yang memberikan hasil bisnis yang nyata
* **Manajemen operasi** yang mengintegrasikan, mengoperasikan, dan memelihara hasil kerja yang memberikan hasil bisnis yang nyata

Implementasi dan Rencana Migrasi akan berdampak pada keluaran dari masing-masing kerangka kerja ini dan akibatnya harus tercermin di dalamnya. Selama langkah ini, pahami kerangka kerja di dalam organisasi dan pastikan bahwa rencana ini dikoordinasikan dan dimasukkan (dalam format ringkasan) ke dalam rencana masing-masing kerangka kerja ini.

Hasil dari langkah ini mungkin Rencana Implementasi dan Migrasi dapat menjadi bagian dari rencana berbeda yang dihasilkan oleh kerangka kerja lain dengan partisipasi Arsitektur Perusahaan.

### 13.3.2 Tetapkan Nilai Bisnis untuk Setiap Paket Pekerjaan
Tetapkan dan tetapkan nilai bisnis untuk setiap paket pekerjaan. Tujuannya adalah untuk pertama menetapkan apa yang merupakan nilai bisnis dalam organisasi, bagaimana nilai dapat diukur, dan kemudian menerapkan ini ke masing-masing proyek dan peningkatan proyek.

Jika Perencanaan Berbasis Kemampuan telah digunakan, maka nilai bisnis yang terkait dengan kemampuan dan peningkatan kemampuan terkait harus digunakan untuk menetapkan nilai bisnis untuk hasil kerja.

Ada beberapa masalah yang akan dibahas dalam kegiatan ini:
* Kriteria Evaluasi Kinerja digunakan oleh manajer portofolio dan kemampuan untuk menyetujui dan memantau kemajuan transformasi arsitektur
* Kriteria Pengembalian Investasi harus dirinci dan ditandatangani oleh berbagai pemangku kepentingan eksekutif
* Nilai bisnis harus didefinisikan serta teknik, seperti rantai nilai, yang akan digunakan untuk menggambarkan peran dalam mencapai hasil bisnis yang nyata
> Nilai bisnis akan digunakan oleh manajer portofolio dan kapabilitas untuk mengalokasikan sumber daya dan, dalam kasus di mana ada pengurangan, nilai bisnis dalam kaitannya dengan pengembalian investasi dapat digunakan untuk menentukan apakah suatu upaya berlanjut, ditunda, atau dibatalkan.
* Faktor Kesuksesan Kritis (_Critical Success Factors_)(CSF) harus ditetapkan untuk menentukan keberhasilan suatu proyek dan/atau peningkatan proyek
> Ini akan memberikan manajer dan pelaksana dengan ukuran seperti apa yang merupakan implementasi yang sukses.
* Ukuran Efektivitas (_Measures of Effectiveness_) (MOE) seringkali merupakan kriteria kinerja dan banyak perusahaan memasukkannya ke dalam CSF
> Jika mereka diperlakukan secara terpisah, harus jelas bagaimana kriteria ini dikelompokkan.
* Kesesuaian Strategis berdasarkan Arsitektur Perusahaan secara keseluruhan (semua tingkatan) akan menjadi faktor penting untuk memungkinkan persetujuan proyek atau inisiatif baru dan untuk menentukan nilai dari setiap hasil kerja.

Gunakan paket pekerjaan sebagai dasar untuk mengidentifikasi proyek yang akan di Implementasi dan Rencana Migrasi. Proyek yang teridentifikasi akan sepenuhnya dikembangkan dalam langkah lain di Fase F. Proyek, dan peningkatan proyek, mungkin memerlukan penyesuaian Peta Jalan Arsitektur dan Dokumen Definisi Arsitektur.

Risiko kemudian harus ditetapkan ke proyek dan peningkatan proyek dengan menggabungkan risiko yang diidentifikasi dalam Matriks Kesenjangan, Solusi, dan Ketergantungan Konsolidasi (dari Fase E).
Perkirakan nilai bisnis untuk setiap proyek dengan menggunakan Teknik Penilaian Nilai Bisnis (lihat Bagian III,Bagian 24.5).

### 13.3.3 Perkiraan Kebutuhan Sumber Daya, Waktu Proyek, dan Kendaraan Ketersediaan/Pengiriman

Langkah ini menentukan sumber daya dan waktu yang diperlukan untuk setiap proyek dan kenaikannya serta memberikan perkiraan biaya awal. Biaya harus dipecah menjadi modal (untuk menciptakan kemampuan) dan operasi dan pemeliharaan (untuk menjalankan dan mempertahankan kemampuan). Peluang harus diidentifikasi di mana biaya yang terkait dengan penyampaian kemampuan baru dan/atau lebih baik dapat diimbangi dengan penonaktifan sistem yang ada. Tetapkan sumber daya yang diperlukan untuk setiap aktivitas dan kumpulkan pada peningkatan proyek dan tingkat proyek

### 13.3.4 Memprioritaskan Proyek Migrasi melalui Pelaksanaan Penilaian Biaya/Manfaat dan Validasi Risiko
Prioritaskan proyek dengan memastikan nilai bisnis mereka terhadap biaya pengirimannya. Pendekatannya adalah pertama-tama menentukan, sejelas mungkin, manfaat bersih dari semua SBB yang disampaikan oleh proyek, dan kemudian memverifikasi bahwa risikonya telah dimitigasi dan diperhitungkan secara efektif. Setelah itu, tujuannya adalah untuk mendapatkan konsensus yang diperlukan untuk membuat daftar prioritas proyek yang akan memberikan dasar untuk alokasi sumber daya.

Penting untuk menemukan semua biaya, dan untuk memastikan bahwa pembuat keputusan memahami manfaat bersih dari waktu ke waktu.
Tinjau risiko untuk memastikan bahwa risiko hasil proyek telah dikurangi sebanyak mungkin. Daftar proyek kemudian diperbarui dengan komentar terkait risiko.

Mintalah para pemangku kepentingan menyepakati prioritas proyek. Kriteria prioritas akan menggunakan unsur-unsur yang diidentifikasi dalam pembuatan draf Roadmap Arsitektur di Fase E serta yang berkaitan dengan agenda masing-masing pemangku kepentingan. Perhatikan bahwa proyek dapat memperoleh prioritas tinggi jika memberikan hasil kritis di jalur menuju beberapa manfaat besar, bahkan jika manfaat langsung dari proyek itu sendiri kecil.

Tinjau penilaian risiko secara formal dan revisi seperlunya untuk memastikan bahwa ada pemahaman penuh tentang risiko sisa yang terkait dengan prioritas dan jalur pendanaan yang diproyeksikan.

### 13.3.5 Mengonfirmasi Roadmap Arsitektur dan Memperbarui Dokumen Definisi Arsitektur
Perbarui Roadmap Arsitektur termasuk semua Arsitektur Transisi. Tinjau pekerjaan hingga saat ini untuk menilai rentang waktu antara Arsitektur Transisi yang seharusnya, dengan mempertimbangkan peningkatan nilai dan kemampuan bisnis serta faktor lainnya, seperti risiko. Setelah peningkatan kemampuan diselesaikan, gabungkan hasil kerja berdasarkan proyek. Ini akan menghasilkan Roadmap Arsitektur yang direvisi.

Ini diperlukan untuk mengoordinasikan pengembangan beberapa contoh bersamaan dari berbagai arsitektur. Tabel Evolusi Keadaan Arsitektur Transisi (lihat Bagian III,Bagian 24.4) dapat digunakan untuk menunjukkan keadaan arsitektur domain yang diusulkan pada berbagai tingkat detail.

Jika pendekatan implementasi telah bergeser sebagai akibat dari konfirmasi peningkatan implementasi, perbarui Dokumen Definisi Arsitektur. Ini mungkin termasuk menetapkan tujuan proyek dan menyelaraskan proyek dan penyampaiannya dengan Arsitektur Transisi untuk membuat Tabel Peningkatan Definisi Arsitektur (lihat Bagian III,Bagian 24.3).

### 13.3.6 Menyelesaikan Implementasi dan Rencana Migrasi
Hasilkan Rencana Implementasi dan Migrasi yang telah selesai. Sebagian besar detail untuk rencana tersebut telah dikumpulkan dan langkah ini menyatukan semuanya dengan menggunakan teknik perencanaan dan manajemen yang diterima.

Ini harus mencakup pengintegrasian semua proyek dan aktivitas serta ketergantungan dan dampak perubahan ke dalam rencana proyek. Setiap Arsitektur Transisi akan bertindak sebagai tonggak portofolio.

Semua dependensi eksternal harus ditangkap dan disertakan, dan ketersediaan sumber daya secara keseluruhan dinilai. Rencana proyek dapat dimasukkan dalam Rencana Implementasi dan Migrasi.

### 13.3.7 Menyelesaikan Siklus Pengembangan Arsitektur dan Dokumen Pembelajaran

Langkah ini mentransisi tata kelola dari pengembangan arsitektur ke realisasi arsitektur. Jika jatuh tempo dari kemampuan Arsitektur menjamin, Model Tata Kelola Implementasi dapat diproduksi (lihat Bagian IV,Bagian 32.2.15).

Pelajaran yang didapat selama pengembangan arsitektur harus didokumentasikan dan ditangkap oleh proses tata kelola yang sesuai di Fase H sebagai masukan untuk mengelola Kemampuan Arsitektur.

Detail Peta Jalan Arsitektur dan Rencana Implementasi dan Migrasi harus dinyatakan pada tingkat detail yang sama dengan Dokumen Definisi Arsitektur yang dikembangkan di Fase B, C, dan D. Jika detail tambahan yang signifikan diperlukan pada fase berikutnya, arsitektur mungkin transisi ke tingkat yang berbeda. Bergantung pada tingkat Arsitektur Target dan Rencana Implementasi dan Migrasi, mungkin perlu untuk mengulangi siklus ADM lainnya pada tingkat detail yang lebih rendah. Lihat Bagian III,Bab 18DanBab 19untuk teknik mengelola iterasi dan berbagai tingkat detail.


## 13.4 Keluaran
Keluaran Fase F dapat mencakup, namun tidak terbatas pada:

1. Implementasi dan Rencana Migrasi, Versi 1.0 (lihat Bagian IV,Bagian 32.2.14), termasuk: 
* — Implementasi dan Strategi Migrasi
* — Perincian proyek dan portofolio implementasi:
> * - Alokasi paket pekerjaan ke proyek dan portofolio
> * - Kemampuan yang diberikan oleh proyek
> * - Hubungan dengan Arsitektur Target dan Arsitektur Transisi apa pun
> * - Tonggak sejarah dan waktu
> * - Struktur rincian kerja
* — Piagam proyek (opsional):
> * - Paket pekerjaan terkait
> * - Nilai bisnis
> * - Risiko, masalah, asumsi, ketergantungan
> * - Kebutuhan sumber daya dan biaya
> * - Manfaat migrasi
> * - Perkiraan biaya opsi migrasi

2. Dokumen Definisi Arsitektur Final (lihat Bagian IV,Bagian 32.2.3), termasuk: 
3. Spesifikasi Persyaratan Arsitektur Akhir (lihat Bagian IV,Bagian 32.2.6)
4. Peta Jalan Arsitektur yang Diselesaikan (lihat Bagian IV,Bagian 32.2.7)
5. Blok Bangunan Arsitektur yang Dapat Digunakan Kembali (lihat Bagian IV,Bagian 32.2.1)
6. Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17) untuk iterasi baru dari siklus ADM (jika ada)
7. Implementasi Model Tata Kelola (jika ada) (lihat Bagian IV,Bagian 32.2.15)
8. Ubah Permintaan untuk Kemampuan Arsitektur yang timbul dari pelajaran yang dipetik

## 13.5 Pendekatan (_Approach_)
Fokus Fase F adalah pembuatan Rencana Implementasi dan Migrasi bekerja sama dengan manajer proyek dan portofolio.

Fase E memberikan Peta Jalan Arsitektur dan Rencana Implementasi dan Migrasi yang tidak lengkap yang membahas Pernyataan Karya Arsitektur. Pada Fase F, Peta Jalan ini dan Rencana Implementasi dan Migrasi terintegrasi dengan aktivitas perubahan perusahaan lainnya.

Kegiatan termasuk menilai ketergantungan, biaya, dan manfaat dari berbagai proyek migrasi dalam konteks kegiatan perusahaan lainnya. Peta Jalan Arsitektur, Versi 0.1 dan Rencana Implementasi dan Migrasi, Versi 0.1 dari Fase E akan membentuk dasar Rencana Implementasi dan Migrasi akhir yang akan mencakup portofolio dan detail tingkat proyek.

Siklus pengembangan arsitektur kemudian harus diselesaikan dan pembelajaran didokumentasikan untuk memungkinkan peningkatan proses yang berkelanjutan.

***
# Bab 14
# Fase G: Tata Kelola Implementasi (Implementation Governance)
Bab ini memberikan pengawasan arsitektur implementasi.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/a0feec55-59e9-43df-97e3-11673dcd6523)
Gambar 14-1 Fase G: Tata Kelola Implementasi

## 14.1 Tujuan
Tujuan Fase G adalah untuk:
* Pastikan kesesuaian dengan Arsitektur Target dengan implementasi proyek
* Lakukan fungsi Tata Kelola Arsitektur yang sesuai untuk solusi dan setiap Permintaan Perubahan arsitektur yang digerakkan oleh implementasi

## 14.2 Masukan
* Bagian ini mendefinisikan input ke Fase G.

### 14.2.1 Bahan Referensi Eksternal untuk Perusahaan
* Bahan referensi arsitektur (lihat Bagian IV,Bagian 32.2.5)

### 14.2.2 Input Non-Arsitektural
* Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17)
* Penilaian Kemampuan (lihat Bagian IV,Bagian 32.2.10)

### 14.2.3 Input Arsitektur
1. Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk: 
* — Lingkup organisasi yang terkena dampak
* — Penilaian kematangan, kesenjangan, dan pendekatan resolusi
* — Peran dan tanggung jawab untuk tim arsitektur
* - Kendala pada pekerjaan arsitektur
* - Kebutuhan anggaran
* — Strategi tata kelola dan dukungan

2. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
* — Metode arsitektur yang disesuaikan
* — Konten arsitektur yang disesuaikan (kiriman dan artefak)
* — Alat yang dikonfigurasi dan digunakan

3. Pernyataan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.20)
4. Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8)
5. Repositori Arsitektur (lihat Bagian IV,Bagian 32.2.5), termasuk:
* - Blok bangunan yang dapat digunakan kembali
* — Model referensi yang tersedia untuk umum
* — Model referensi khusus organisasi
* - Standar organisasi

6. Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3)
7. Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk: 
* — Persyaratan arsitektur
* — Hasil analisis kesenjangan (dari Arsitektur Bisnis, Data, Aplikasi, dan Teknologi)

8. Roadmap Arsitektur (lihat Bagian IV,Bagian 32.2.7)
9. Implementasi Model Tata Kelola (lihat Bagian IV,Bagian 32.2.15)
10. Kontrak Arsitektur (standar) (lihat Bagian VI,Bab 43)
11. Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17) diidentifikasi selama Fase E dan F
12. Rencana Implementasi dan Migrasi (lihat Bagian IV,Bagian 32.2.14)

## 14.3 Langkah (_Steps_)
Tingkat detail yang dibahas dalam Fase G akan bergantung pada ruang lingkup dan tujuan dari upaya arsitektur secara keseluruhan.

Urutan langkah-langkah dalam Fase G serta waktu dimulai dan diselesaikan secara formal harus disesuaikan dengan situasi yang dihadapi sesuai dengan Tata Kelola Arsitektur yang ditetapkan.

Langkah-langkah dalam Fase G adalah sebagai berikut:
* Konfirmasikan ruang lingkup dan prioritas penerapan dengan manajemen pengembangan (lihatBagian 14.3.1)
* Identifikasi sumber daya dan keterampilan penyebaran (lihatBagian 14.3.2)
* Panduan pengembangan penyebaran solusi (lihatBagian 14.3.3)
* Lakukan tinjauan Kepatuhan Arsitektur Perusahaan (lihatBagian 14.3.4)
* Menerapkan operasi bisnis dan TI (lihatBagian 14.3.5)
* Lakukan review pasca-implementasi dan tutup implementasi (lihatBagian 14.3.6)

### 14.3.1 Konfirmasi Ruang Lingkup dan Prioritas Penerapan dengan Manajemen Pengembangan
* Tinjau hasil perencanaan migrasi dan buat rekomendasi tentang penerapan
* Identifikasi prioritas Arsitektur Perusahaan untuk tim pengembangan
* Identifikasi masalah penerapan dan buat rekomendasi
* Identifikasi blok bangunan untuk penggantian, pembaruan, dll.
* Melakukan gap analysis pada Enterprise Architecture dan framework solusi
Kesenjangan dalam kerangka solusi perusahaan yang ada perlu diidentifikasi dan Solution Building Blocks (SBB) spesifik yang diperlukan untuk mengisi kesenjangan ini akan diidentifikasi oleh Arsitek Solusi. SBB ini mungkin memiliki hubungan satu-ke-satu atau banyak-ke-satu
proyek. Arsitek Solusi perlu menentukan dengan tepat bagaimana hal ini akan dilakukan. Mungkin ada proyek lain yang mengerjakan kemampuan yang sama ini dan Arsitek Solusi perlu memastikan bahwa mereka dapat memanfaatkan nilai terbaik dari investasi ini.

* Membuat laporan analisis kesenjangan

### 14.3.2 Mengidentifikasi Sumber Daya dan Keterampilan Penerapan
Sumber daya proyek akan mencakup sumber daya pengembangan yang perlu dididik dalam penyampaian Arsitektur Perusahaan secara keseluruhan dan ekspektasi dari proyek pengembangan dan implementasi spesifik.

Pertimbangan berikut harus ditangani dalam langkah ini:
* Identifikasi metode pengembangan sistem yang diperlukan untuk pengembangan solusi
> Catatan : Ada berbagai metode dan alat pengembangan sistem yang tersedia untuk tim proyek. Metode idealnya harus dapat beroperasi dengan output arsitektur; misalnya, menghasilkan kode dari artefak arsitektur yang dikirimkan hingga saat ini. Hal ini dapat dicapai melalui penggunaan bahasa pemodelan yang digunakan untuk pengembangan Enterprise Architecture yang dapat ditangkap sebagai masukan untuk alat pengembangan sistem dan dengan demikian mengurangi biaya pengembangan solusi.

* Pastikan bahwa metode pengembangan sistem memungkinkan umpan balik kepada tim arsitektur tentang desain

### 14.3.3 Panduan Pengembangan Penyebaran Solusi
1. Merumuskan rekomendasi proyek
Untuk setiap proyek implementasi dan penerapan terpisah, lakukan hal berikut:
* — Mendokumentasikan ruang lingkup proyek individu dalam analisis dampak
* — Mendokumentasikan persyaratan strategis (dari perspektif arsitektural) dalam analisis dampak
* — Permintaan Perubahan Dokumen (seperti dukungan untuk antarmuka standar) dalam analisis dampak
* — Aturan dokumen untuk kesesuaian dalam analisis dampak
* — Mendokumentasikan persyaratan garis waktu dari peta jalan dalam analisis dampak

2. Kontrak Arsitektur Dokumen
* — Dapatkan tanda tangan dari semua organisasi berkembang dan organisasi sponsor
3. Perbarui direktori dan repositori Enterprise Continuum untuk mendapatkan solusi
4. Memandu pengembangan model operasi bisnis & TI untuk layanan
5. Menyediakan persyaratan layanan yang berasal dari Arsitektur Perusahaan
6. Panduan definisi persyaratan operasional bisnis & TI
7. Melakukan analisis kesenjangan antara Arsitektur Solusi dan operasi
8. Menghasilkan Rencana Implementasi

### 14.3.4 Melakukan Tinjauan Kepatuhan Arsitektur Perusahaan
* Tinjau tata kelola implementasi yang sedang berlangsung dan Kepatuhan Arsitektur untuk setiap blok bangunan
* Melakukan review pasca pengembangan
* Tutup bagian pengembangan dari proyek penerapan

### 14.3.5 Menerapkan Operasi Bisnis dan TI
* Melaksanakan proyek penyebaran termasuk: implementasi pengiriman layanan TI; pelaksanaan penyampaian layanan bisnis; pengembangan keterampilan & implementasi pelatihan; publikasi dokumentasi komunikasi
* Publikasikan Arsitektur Dasar baru ke Repositori Arsitektur dan perbarui repositori lain yang terpengaruh, seperti penyimpanan manajemen konfigurasi operasional

### 14.3.6 Melakukan Tinjauan Pasca Implementasi dan Menutup Implementasi
* Melakukan review pasca implementasi
* Publikasikan ulasan dan tutup proyek

Penutupan pada Fase G adalah saat solusi diterapkan sepenuhnya satu kali.

14.4 Keluaran (_Outputs_)
Keluaran Fase G dapat mencakup, namun tidak terbatas pada:
1. Kontrak Arsitektur (ditandatangani) (lihat Bagian VI,Bab 43), seperti yang direkomendasikan dalam arsitektur yang diimplementasikan sesuai arsitektur
2. Penilaian Kepatuhan (lihat Bagian IV,Bagian 32.2.13)
3. Permintaan Perubahan (lihat Bagian IV,Bagian 32.2.11)
4. Solusi sesuai arsitektur yang diterapkan termasuk:
* — Sistem yang diimplementasikan sesuai arsitektur
> **Catatan** : Sistem yang diimplementasikan sebenarnya merupakan output dari proses pengembangan. Namun, mengingat pentingnya output ini, maka dinyatakan di sini sebagai output dari ADM. Keterlibatan langsung staf arsitektur dalam implementasi akan bervariasi menurut kebijakan organisasi, seperti yang dijelaskan dalam Bagian VI,Bab 44.
* — Repositori Arsitektur Terpopulasi
* — Rekomendasi dan dispensasi kepatuhan arsitektur
* — Rekomendasi tentang persyaratan penyampaian layanan
* — Rekomendasi tentang metrik kinerja
* — Perjanjian Tingkat Layanan (SLA)
* — Architecture Vision, diperbarui setelah implementasi
* — Dokumen Definisi Arsitektur, diperbarui setelah implementasi
* — Model operasi bisnis dan TI untuk solusi yang diimplementasikan

## 14.5 Pendekatan (Approach)
Di sinilah semua informasi untuk keberhasilan pengelolaan berbagai proyek implementasi disatukan. Perhatikan bahwa, sejalan dengan Fase G, ada pelaksanaan proses pengembangan khusus organisasi, di mana pengembangan sebenarnya terjadi.

Untuk memungkinkan realisasi awal dari nilai dan manfaat bisnis, dan untuk meminimalkan risiko dalam program transformasi dan migrasi, pendekatan yang disukai adalah menerapkan Arsitektur Target sebagai rangkaian transisi. Setiap transisi mewakili langkah tambahan menuju target, dan masing-masing memberikan manfaat bisnis dengan caranya sendiri. Oleh karena itu, pendekatan keseluruhan dalam Fase G adalah untuk:

* Tetapkan program implementasi yang memungkinkan pengiriman Arsitektur Transisi yang disetujui untuk implementasi selama fase Perencanaan Migrasi
* Mengadopsi jadwal penyebaran bertahap yang mencerminkan prioritas bisnis yang terkandung dalam Roadmap Arsitektur
* Ikuti standar organisasi untuk Tata Kelola perusahaan, TI, dan Arsitektur
* Gunakan pendekatan manajemen program/portofolio organisasi, jika ada
* Tentukan kerangka kerja operasi untuk memastikan umur panjang yang efektif dari solusi yang diterapkan

Fase G menetapkan hubungan antara arsitektur dan organisasi implementasi, melalui Kontrak Arsitektur.

Rincian proyek dikembangkan, termasuk:
* Nama, deskripsi, dan tujuan
* Cakupan, kiriman, dan kendala
* Ukuran efektivitas
* Kriteria penerimaan
* Risiko dan masalah

Tata kelola implementasi terkait erat dengan Tata Kelola Arsitektur secara keseluruhan, yang dibahas di Bagian VI,Bab 44.

Aspek kunci dari Fase G adalah memastikan kesesuaian dengan arsitektur yang ditentukan, tidak hanya oleh proyek implementasi, tetapi juga oleh proyek lain yang sedang berjalan di dalam perusahaan. Pertimbangan terkait hal ini dijelaskan secara rinci di Bagian VI,Bab 42.

# Bab 15
# Fase H: Manajemen Perubahan Arsitektur (Architecture Change Management)
Bab ini membahas penetapan prosedur untuk mengelola perubahan pada arsitektur 

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/44491e2e-85fb-4d6c-b45a-2a52fdecbe59)

## 15.1 Tujuan(Objectives)
Tujuan Fase H adalah untuk:
* Pastikan bahwa siklus hidup arsitektur dipertahankan
* Pastikan bahwa Kerangka Tata Kelola Arsitektur dijalankan
* Pastikan Kemampuan Arsitektur Perusahaan memenuhi persyaratan saat ini

## 15.2 Masukan (Inputs)
Bagian ini mendefinisikan input ke Fase H.

### 15.2.1 Bahan Referensi Eksternal untuk Perusahaan (Reference Materials External to the Enterprise)
* Bahan referensi arsitektur (lihat Bagian IV,Bagian 32.2.5)

### 15.2.2 Input Non-Arsitektural
* Permintaan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17)

### 15.2.3 Input Arsitektur
1. Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk: 
* — Lingkup organisasi yang terkena dampak
* — Penilaian kematangan, kesenjangan, dan pendekatan resolusi
* — Peran dan tanggung jawab untuk tim arsitektur
* - Kendala pada pekerjaan arsitektur
* - Kebutuhan anggaran
* — Strategi tata kelola dan dukunga

2. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
* — Metode arsitektur yang disesuaikan
* — Konten arsitektur yang disesuaikan (kiriman dan artefak)
* — Alat yang dikonfigurasi dan digunakan

3. Pernyataan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.20)
4. Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8)
5. Repositori Arsitektur (lihat Bagian IV,Bagian 32.2.5), termasuk:
* - Blok bangunan yang dapat digunakan kembali
* — Model referensi yang tersedia untuk umum
* — Model referensi khusus organisasi
* - Standar organisasi

6. Dokumen Definisi Arsitektur (lihat Bagian IV,Bagian 32.2.3)
7. Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6), termasuk:
* — Hasil analisis kesenjangan (dari Arsitektur Bisnis, Data, Aplikasi, dan Teknologi)
* - Persyaratan arsitektur

8. Roadmap Arsitektur (lihat Bagian IV,Bagian 32.2.7)
9. Permintaan Perubahan (lihat Bagian IV,Bagian 32.2.11), — perubahan teknologi:
* — Laporan teknologi baru
* — Inisiatif pengurangan biaya manajemen aset
* — Laporan penarikan teknologi
* — Inisiatif standar

10. Permintaan Perubahan (lihat Bagian IV,Bagian 32.2.11), — perubahan bisnis:
* — Perkembangan bisnis
* — Pengecualian bisnis
* — Inovasi bisnis
* — Inovasi teknologi bisnis
* — Perkembangan perubahan strategis

11. Permintaan Perubahan (lihat Bagian IV,Bagian 32.2.11), — dari pelajaran yang dipetik
12. Implementasi Model Tata Kelola (lihat Bagian IV,Bagian 32.2.15)
13. Kontrak Arsitektur (ditandatangani) (lihat Bagian VI,Bab 43)
14. Penilaian Kepatuhan (lihat Bagian IV,Bagian 32.2.13)
15. Rencana Implementasi dan Migrasi (lihat Bagian IV,Bagian 32.2.14)

## 15.3 Langkah (Steps)
Tingkat detail yang dibahas dalam Fase H akan bergantung pada ruang lingkup dan tujuan dari upaya arsitektur secara keseluruhan.

Urutan langkah-langkah dalam Fase H serta waktu dimulai dan diselesaikan secara formal harus disesuaikan dengan situasi yang ada sesuai dengan Tata Kelola Arsitektur yang ditetapkan.

Langkah-langkah dalam Fase H adalah sebagai berikut:
* Menetapkan proses realisasi nilai (lihatBagian 15.3.1)
* Terapkan alat pemantauan (lihatBagian 15.3.2)
* Mengelola risiko (lihatBagian 15.3.3)
* Berikan analisis untuk manajemen perubahan arsitektur (lihatBagian 15.3.4)
* Kembangkan persyaratan perubahan untuk memenuhi target kinerja (lihatBagian 15.3.5)
* Mengelola proses tata kelola (lihatBagian 15.3.6)
* Aktifkan proses untuk mengimplementasikan perubahan (lihatBagian 15.3.7)

### 15.3.1 Menetapkan Proses Realisasi Nilai
Mempengaruhi proyek bisnis untuk mengeksploitasi Arsitektur Perusahaan untuk realisasi nilai (hasil).

### 15.3.2 Menyebarkan Alat Pemantauan (Deploy Monitoring Tools)
Pastikan alat pemantauan diterapkan dan diterapkan untuk mengaktifkan hal-hal berikut:
* Memantau perubahan teknologi yang dapat berdampak pada Arsitektur Baseline
* Memantau perubahan bisnis yang dapat memengaruhi Arsitektur Baseline
* Pelacakan nilai bisnis; misalnya, metode penilaian investasi untuk menentukan metrik nilai untuk tujuan bisnis
* Memantau kematangan Kemampuan Arsitektur Perusahaan
* Lacak dan nilai program manajemen aset
* Lacak kinerja dan penggunaan QoS
* Menentukan dan melacak persyaratan kelangsungan bisnis

### 15.3.3 Mengelola Risiko (Manage Risks)
Mengelola risiko Arsitektur Perusahaan dan memberikan rekomendasi untuk strategi TI.

### 15.3.4 Memberikan Analisis untuk Manajemen Perubahan Arsitektur (Provide Analysis for Architecture Change Management)
Berikan analisis untuk manajemen perubahan arsitektur:

* Menganalisis kinerja
* Lakukan tinjauan kinerja Arsitektur Perusahaan dengan manajemen layanan
* Menilai Permintaan Perubahan dan pelaporan untuk memastikan bahwa realisasi nilai yang diharapkan dan harapan Perjanjian Tingkat Layanan (SLA) pelanggan terpenuhi
* Melakukan analisis kesenjangan kinerja Enterprise Architecture
* Pastikan permintaan manajemen perubahan mematuhi Tata Kelola Arsitektur Perusahaan dan kerangka kerja

### 15.3.5 Mengembangkan Persyaratan Perubahan untuk Memenuhi Target Kinerja (Develop Change Requirements to Meet Performance Targets)
Membuat rekomendasi tentang persyaratan perubahan untuk memenuhi target kinerja dan pengembangan posisi untuk bertindak

### 15.3.6 Mengelola Proses Tata Kelola (Manage Governance Process)
Kelola proses tata kelola dan kerangka kerja untuk arsitektur:
* Atur pertemuan Dewan Arsitektur (atau Dewan Pengurus lainnya)
* Menyelenggarakan rapat Badan Arsitektur dengan tujuan rapat untuk memutuskan penanganan perubahan (teknologi dan bisnis dan dispensasi)


### 15.3.7 Mengaktifkan Proses untuk Menerapkan Perubahan (Activate the Process to Implement Change)
Aktifkan proses arsitektur untuk mengimplementasikan perubahan:
* Buat Permintaan Pekerjaan Arsitektur baru dan permintaan investasi
* Pastikan setiap perubahan yang diterapkan dalam fase ini ditangkap dan didokumentasikan dalam Repositori Arsitektur

## 15.4 Keluaran (Outputs)
Keluaran Fase H dapat mencakup, namun tidak terbatas pada:
* Pembaruan arsitektur (untuk perubahan pemeliharaan)
* Perubahan kerangka kerja dan prinsip arsitektur (untuk perubahan pemeliharaan)
* Permintaan Baru untuk Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.17), untuk pindah ke siklus lain (untuk perubahan besar)
* Pernyataan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.20), diperbarui jika perlu
* Kontrak Arsitektur (lihat Bagian IV,Bab 43), diperbarui jika perlu
* Penilaian Kepatuhan (lihat Bagian IV,Bagian 32.2.13), diperbarui jika perlu

## 15.5 Pendekatan
Tujuan dari proses manajemen perubahan arsitektur adalah untuk memastikan bahwa arsitektur mencapai target nilai bisnis aslinya. Ini termasuk mengelola perubahan pada arsitektur dengan cara yang kohesif dan dirancang.

Proses ini biasanya menyediakan pemantauan terus-menerus atas hal-hal seperti permintaan tata kelola, perkembangan baru dalam teknologi, dan perubahan dalam lingkungan bisnis. Ketika perubahan teridentifikasi, manajemen perubahan akan menentukan apakah akan memulai siklus evolusi arsitektur baru secara formal.

Selain itu, proses manajemen perubahan arsitektur bertujuan untuk membangun dan mendukung Arsitektur Perusahaan yang diimplementasikan sebagai arsitektur yang dinamis; yaitu, seseorang yang memiliki fleksibilitas untuk berkembang dengan cepat dalam menanggapi perubahan teknologi dan lingkungan bisnis.

Pemantauan pertumbuhan dan penurunan bisnis merupakan aspek penting dari fase ini. Penggunaan Enterprise Arsitektur adalah bagian terpenting dari siklus pengembangan arsitektur. Terlalu sering bisnis ditinggalkan dengan Arsitektur Perusahaan yang berfungsi untuk organisasi kemarin tetapi mungkin tidak memberikan kembali kemampuan yang memadai untuk memenuhi kebutuhan perusahaan hari ini dan besok.

Dalam banyak kasus, arsitektur tetap cocok, tetapi solusi yang mendasarinya mungkin tidak, dan diperlukan beberapa perubahan. Arsitek Perusahaan perlu menyadari persyaratan perubahan ini dan menganggap ini sebagai bagian penting dari pembaruan arsitektur yang konstan.

Pengukuran kapasitas dan rekomendasi untuk area perencanaan aspek kunci dari fase ini. Sementara arsitektur telah dibangun untuk menghadirkan Arsitektur Bisnis yang mapan dengan kapasitas yang disepakati selama siklus hidup Arsitektur Perusahaan ini, pertumbuhan atau penurunan penggunaan perlu terus dinilai untuk memastikan bahwa nilai bisnis maksimum tercapai.

Misalnya, beberapa Arsitektur Solusi mungkin tidak dapat diskalakan dengan faktor besar — ​​katakanlah 10 — atau solusi alternatif mungkin lebih ekonomis saat ditingkatkan. Meskipun spesifikasi arsitektur mungkin tidak berubah, solusi atau konteks operasionalnya dapat berubah.

Jika manajemen kinerja dan pelaporan telah dibangun ke dalam produk kerja melalui fase sebelumnya, maka fase ini adalah tentang memastikan keefektifannya. Jika perlu ada pemantauan atau pelaporan tambahan, maka fase ini akan menangani perubahannya.

Proses manajemen nilai dan perubahan, setelah ditetapkan, akan menentukan:
* Keadaan di mana Arsitektur Perusahaan, atau bagian darinya, akan diizinkan untuk berubah setelah penerapan, dan proses yang akan terjadi
* Keadaan di mana siklus pengembangan arsitektur akan dimulai lagi untuk mengembangkan arsitektur baru

Proses manajemen perubahan arsitektur sangat erat kaitannya dengan proses Tata Kelola Arsitektur perusahaan, dan dengan manajemen Kontrak Arsitektur (lihat Bagian VI,Bab 43) antara fungsi arsitektur dan pengguna bisnis perusahaan.

Dalam Fase H, badan tata kelola harus menetapkan kriteria untuk menilai apakah Permintaan Perubahan hanya menjamin pembaruan arsitektur atau apakah perlu memulai siklus baru Metode Pengembangan Arsitektur (ADM). Sangat penting untuk menghindari "keanggunan merayap", dan badan tata kelola harus terus mencari perubahan yang berhubungan langsung dengan nilai bisnis.

Laporan Kepatuhan Arsitektur harus menyatakan apakah perubahan sesuai dengan arsitektur saat ini. Jika tidak sesuai, pengecualian dapat diberikan dengan alasan yang sah. Jika perubahan berdampak besar pada arsitektur, maka strategi untuk mengelola dampaknya harus ditentukan.

Panduan untuk menetapkan kriteria ini sulit untuk ditentukan, karena banyak perusahaan menerima risiko secara berbeda, tetapi saat ADM diterapkan, tingkat kematangan badan tata kelola akan meningkat, dan kriteria akan menjadi jelas untuk kebutuhan khusus.

### 15.5.1 Pendorong Perubahan (Drivers for Change)
Tujuan utama pengembangan Arsitektur Perusahaan sejauh ini adalah arahan strategis dan arsitektur top-down dan pembuatan proyek untuk mencapai kemampuan perusahaan. Namun, Enterprise Architecture tidak beroperasi dalam ruang hampa. Biasanya ada infrastruktur dan bisnis yang sudah memberikan nilai.

Mungkin juga ada pendorong perubahan yang seringkali dari bawah ke atas, berdasarkan pada modifikasi infrastruktur yang ada untuk meningkatkan fungsionalitas. Arsitektur Perusahaan mengubah paradigma ini dengan pendekatan top-down strategis sampai tingkat tertentu, meskipun pengiriman kenaikan membuat persamaan menjadi lebih kompleks.

Ada tiga cara untuk mengubah infrastruktur yang ada yang harus diintegrasikan:
* Strategis, perubahan terarah dari atas ke bawah untuk meningkatkan atau menciptakan kapabilitas baru (modal)
* Perubahan bottom-up untuk memperbaiki atau meningkatkan kemampuan (operasi dan pemeliharaan) untuk infrastruktur di bawah manajemen operasi
* Pengalaman dengan peningkatan proyek yang disampaikan sebelumnya dalam perawatan manajemen operasi, tetapi masih disampaikan oleh proyek yang sedang berlangsung

Tata kelola harus menangani koordinasi Permintaan Perubahan ini, ditambah perlu ada proses pembelajaran untuk memungkinkan masalah dengan peningkatan yang baru disampaikan untuk diselesaikan dan perubahan dibuat pada Arsitektur Target yang dirancang dan direncanakan.

Proses pelajaran yang dipetik memastikan bahwa kesalahan dilakukan sekali dan tidak diulang. Mereka dapat datang dari mana saja dan siapa saja dan mencakup segala aspek Arsitektur Perusahaan di tingkat mana pun (strategis, definisi Arsitektur Perusahaan, transisi, atau proyek). Seringkali pelajaran terkait Arsitektur Perusahaan mungkin merupakan hasil tidak langsung dari pelajaran yang dipelajari di tempat lain dalam organisasi.

Dewan Arsitektur (lihat Bagian VI,Bab 41) menilai dan menyetujui Permintaan Perubahan (RFC). RFC biasanya sebagai respons terhadap masalah yang diketahui tetapi juga dapat mencakup perbaikan. Tantangan bagi Dewan Arsitektur saat menangani RFC adalah untuk menentukan apakah harus disetujui atau apakah proyek dalam Arsitektur Transisi akan menyelesaikan masalah tersebut.

Saat menilai proyek atau solusi yang sesuai dengan arsitektur, mungkin juga ada kasus ketika solusi inovatif atau RFC mendorong perubahan dalam arsitektur.

Selain itu, ada banyak driver terkait teknologi untuk Permintaan Perubahan arsitektur. Misalnya:
* Laporan teknologi baru
* Pengurangan biaya manajemen aset
* Penarikan teknologi
* Inisiatif standar

Jenis Permintaan Perubahan ini biasanya dapat dikelola terutama melalui manajemen perubahan perusahaan dan proses Tata Kelola Arsitektur.
Selain itu, ada business driver untuk perubahan arsitektur, antara lain:
* Perkembangan bisnis seperti biasa
* Pengecualian bisnis
* Inovasi bisnis
* Inovasi teknologi bisnis
* Perubahan strategis

Jenis Permintaan Perubahan ini sering menghasilkan pengembangan ulang arsitektur yang lengkap, atau setidaknya dalam iterasi bagian dari siklus pengembangan arsitektur, seperti yang dijelaskan di bawah ini.


### 15.5.2 Proses Manajemen Perubahan Arsitektur Perusahaan
Proses manajemen perubahan Enterprise Architecture perlu menentukan bagaimana perubahan dikelola, teknik apa yang diterapkan, dan metodologi apa yang digunakan. Proses tersebut juga memerlukan fungsi penyaringan yang menentukan fase mana dari proses pengembangan arsitektur yang dipengaruhi oleh persyaratan. Misalnya, perubahan yang hanya memengaruhi migrasi mungkin tidak menarik dalam fase pengembangan arsitektur.

Ada banyak pendekatan yang valid untuk manajemen perubahan, dan berbagai teknik dan metodologi manajemen yang dapat digunakan untuk mengelola perubahan; misalnya, metode manajemen proyek seperti PRINCE2, metode manajemen layanan seperti ITIL, metode konsultasi manajemen seperti Catalyst, dan masih banyak lagi. Suatu perusahaan yang sudah memiliki proses manajemen perubahan di bidang selain arsitektur (misalnya, dalam pengembangan sistem atau manajemen proyek) mungkin dapat mengadaptasinya untuk digunakan dalam kaitannya dengan arsitektur.

Berikut ini menjelaskan pendekatan untuk manajemen perubahan, yang ditujukan terutama untuk mendukung Arsitektur Perusahaan yang dinamis, yang dapat dipertimbangkan untuk digunakan jika tidak ada proses serupa saat ini.

Pendekatan ini didasarkan pada pengklasifikasian perubahan arsitektur yang diperlukan ke dalam salah satu dari tiga kategori:
* Perubahan penyederhanaan : perubahan penyederhanaan biasanya dapat ditangani melalui teknik manajemen perubahan
* Perubahan bertahap : perubahan inkremental mungkin mampu ditangani melalui teknik manajemen perubahan, atau mungkin memerlukan arsitektur ulang sebagian, tergantung pada sifat perubahan (lihatBagian 15.5.3untuk pedoman)
* Perubahan arsitektur ulang : are-architecting change mengharuskan seluruh arsitektur melalui siklus pengembangan arsitektur lagi

Cara lain untuk melihat ketiga pilihan ini adalah dengan mengatakan bahwa perubahan penyederhanaan ke arsitektur sering didorong oleh kebutuhan untuk mengurangi investasi; perubahan bertahap didorong oleh persyaratan untuk mendapatkan nilai tambah dari investasi yang ada; dan perubahan arsitektur kembali didorong oleh kebutuhan untuk meningkatkan investasi guna menciptakan nilai baru untuk eksploitasi.

Untuk menentukan apakah suatu perubahan adalah penyederhanaan, inkremental, atau re-arsitektur, kegiatan berikut dilakukan:
1. Registrasi semua kejadian yang dapat berdampak pada arsitektur
2. Alokasi dan manajemen sumber daya untuk tugas arsitektur
3. Proses atau peran yang bertanggung jawab atas sumber daya arsitektur harus membuat penilaian tentang apa yang harus dilakukan
4. Evaluasi dampak

### 15.5.3 Pedoman Pemeliharaan versus Perancangan Ulang Arsitektur
Pedoman yang baik adalah:
* Jika perubahan berdampak pada dua pemangku kepentingan atau lebih, kemungkinan besar diperlukan desain ulang arsitektur dan masuk kembali ke ADM
* Jika perubahan hanya berdampak pada satu pemangku kepentingan, maka kemungkinan besar akan menjadi kandidat untuk manajemen perubahan
* Jika perubahan dapat diizinkan berdasarkan dispensasi, maka kemungkinan besar akan menjadi kandidat untuk manajemen perubahan

Misalnya:
* Jika dampaknya signifikan untuk strategi bisnis, maka mungkin ada kebutuhan untuk mengulang keseluruhan Arsitektur Perusahaan — sehingga pendekatan arsitektur ulang
* Jika teknologi atau standar baru muncul, mungkin ada kebutuhan untuk menyegarkan kembali Arsitektur Teknologi, tetapi tidak seluruh Arsitektur Perusahaan—sehingga perubahan bertahap
* Jika perubahannya pada tingkat infrastruktur — misalnya, sepuluh sistem dikurangi atau diubah menjadi satu sistem — ini mungkin tidak mengubah arsitektur di atas lapisan fisik, tetapi akan mengubah Deskripsi Dasar dari Arsitektur Teknologi; ini akan menjadi perubahan penyederhanaan yang ditangani melalui teknik manajemen perubahan

Secara khusus, siklus penyegaran (arsitektur ulang sebagian atau seluruhnya) mungkin diperlukan jika:
* Foundation Architecture perlu diselaraskan kembali dengan strategi bisnis
* Perubahan substansial diperlukan untuk komponen dan pedoman untuk digunakan dalam penerapan arsitektur
* Standar signifikan yang digunakan dalam arsitektur produk diubah yang berdampak signifikan bagi pengguna akhir; misalnya, perubahan peraturan

Jika ada kebutuhan untuk siklus penyegaran, maka Permintaan Pekerjaan Arsitektur baru harus dikeluarkan (untuk pindah ke siklus lain).

***
# Bab 16
# Manajemen Persyaratan Arsitektur ADM (_ADM Architecture Requirements Management_)

Bab ini membahas proses mengelola persyaratan arsitektur di seluruh ADM.Pendahuluan
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/ad33131d-cdfc-45d2-b5a5-92f306e301c9)

Gambar 16-1 Manajemen Persyaratan Arsitektur ADM

## 16.1 Tujuan  (Objectives)
Tujuan dari fase Manajemen Persyaratan adalah untuk:
* Pastikan bahwa proses Manajemen Persyaratan dipertahankan dan beroperasi untuk semua fase ADM yang relevan
* Mengelola persyaratan arsitektur yang teridentifikasi selama pelaksanaan siklus atau fase ADM
* Pastikan bahwa persyaratan arsitektur yang relevan tersedia untuk digunakan oleh setiap fase saat fase dijalankan

## 16.2 Masukan (Inputs)
Input ke fase Manajemen Persyaratan adalah:

1. Repositori Arsitektur yang terisi (lihat Bagian IV,Bagian 32.2.5)
2. Model Organisasi untuk Arsitektur Perusahaan (lihat Bagian IV,Bagian 32.2.16), termasuk: 
* — Lingkup organisasi yang terkena dampak
* — Penilaian kematangan, kesenjangan, dan pendekatan resolusi
* — Peran dan tanggung jawab untuk tim arsitektur
* - Kendala pada pekerjaan arsitektur
* - Kebutuhan anggaran
* — Strategi tata kelola dan dukungan

3. Kerangka Kerja Arsitektur yang Disesuaikan (lihat Bagian IV,Bagian 32.2.21), termasuk:
* — Metode arsitektur yang disesuaikan
* — Konten arsitektur yang disesuaikan (kiriman dan artefak)
* — Alat yang dikonfigurasi dan digunakan

4. Pernyataan Pekerjaan Arsitektur (lihat Bagian IV,Bagian 32.2.20)
5. Visi Arsitektur (lihat Bagian IV,Bagian 32.2.8)
6. Persyaratan arsitektur, mengisi Spesifikasi Persyaratan Arsitektur (lihat Bagian IV,Bagian 32.2.6)
7. Penilaian Dampak Persyaratan (lihat Bagian IV,Bagian 32.2.18)

## 16.3 Langkah (Steps)
Langkah-langkah dalam fase Manajemen Persyaratan dijelaskan dalam tabel di bawah ini:
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/a84ad59a-410a-4c38-9643-5d7d3a06c113)

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/46a4670b-009b-4b94-a81f-daeb30650479)

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/585a69bd-3494-4abb-b4ef-f2bf481b3587)

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/573efac1-04cb-45a3-8932-8209b25db9c9)

## 16.4 Keluaran (Outputs)
Keluaran dari proses Manajemen Persyaratan dapat mencakup, namun tidak terbatas pada:
* Penilaian Dampak Persyaratan (lihat Bagian IV,Bagian 32.2.18)
* Spesifikasi Persyaratan Arsitektur yang Diperbarui (lihat Bagian IV,Bagian 32.2.6), jika diperlukan

Repositori Persyaratan Arsitektur akan diperbarui sebagai bagian dari fase Manajemen Persyaratan dan harus berisi semua informasi persyaratan.

Ketika persyaratan baru muncul, atau yang sudah ada diubah, Pernyataan Dampak Persyaratan dihasilkan, yang mengidentifikasi fase ADM yang perlu ditinjau kembali untuk mengatasi perubahan tersebut. Pernyataan tersebut melewati berbagai iterasi hingga versi final, yang mencakup implikasi penuh dari persyaratan (misalnya, biaya, rentang waktu, dan metrik bisnis) pada pengembangan arsitektur. Setelah persyaratan untuk siklus ADM saat ini diselesaikan, maka Spesifikasi Persyaratan Arsitektur harus diperbarui.

## 16.5 Pendekatan (Approach)
### 16.5.1 Umum (General)
Sebagaimana ditunjukkan oleh lingkaran "Manajemen Persyaratan" di tengah grafik ADM, ADM terus didorong oleh proses Manajemen Persyaratan.

Penting untuk dicatat bahwa lingkaran Manajemen Persyaratan menunjukkan bukan kumpulan persyaratan statis, tetapi proses dinamis di mana persyaratan untuk Arsitektur Perusahaan dan perubahan selanjutnya pada persyaratan tersebut diidentifikasi, disimpan, dan dimasukkan ke dalam dan keluar dari fase ADM yang relevan, dan juga antara siklus ADM.

Kemampuan untuk menghadapi perubahan persyaratan sangat penting. Arsitektur adalah aktivitas yang pada dasarnya berkaitan dengan ketidakpastian dan perubahan — "area abu-abu" antara apa yang dicita-citakan oleh pemangku kepentingan dan apa yang dapat ditentukan dan direkayasa sebagai solusi. Oleh karena itu, persyaratan arsitektur selalu dapat berubah dalam praktiknya. Selain itu, arsitektur sering berurusan dengan pendorong dan kendala, banyak di antaranya berada di luar kendali perusahaan (perubahan kondisi pasar, undang-undang baru, dll.), dan yang dapat menghasilkan perubahan persyaratan dengan cara yang tidak terduga.

Perhatikan juga bahwa proses Manajemen Persyaratan itu sendiri tidak membuang, menangani, atau memprioritaskan persyaratan apa pun; ini dilakukan dalam fase ADM yang relevan. Ini hanyalah proses untuk mengelola persyaratan di seluruh ADM secara keseluruhan.

Direkomendasikan agar Repositori Persyaratan Arsitektur (lihat Bagian IV,Bagian 37.6) digunakan untuk merekam dan mengelola semua persyaratan arsitektur. Berbeda dengan Spesifikasi Persyaratan Arsitektur, dan Penilaian Dampak Persyaratan, Repositori Persyaratan Arsitektur dapat menyimpan informasi dari beberapa siklus ADM.

### 16.5.2 Pengembangan Persyaratan (Requirements Development)
Persyaratan tingkat tinggi pertama diartikulasikan sebagai bagian dari Architecture Vision, dihasilkan melalui skenario bisnis atau teknik analog.

Setiap fase ADM, dari Pendahuluan hingga Fase H, harus memilih persyaratan yang disetujui untuk fase tersebut sebagaimana diadakan di Repositori Persyaratan Arsitektur dan Spesifikasi Persyaratan Arsitektur. Pada penyelesaian fase status semua persyaratan tersebut perlu diperbarui. Selama fase eksekusi, persyaratan baru yang dihasilkan untuk pekerjaan arsitektur masa depan dalam lingkup Pernyataan Pekerjaan Arsitektur saat ini perlu didokumentasikan dalam Spesifikasi Persyaratan Arsitektur, dan persyaratan baru yang berada di luar cakupan Pernyataan Pekerjaan Arsitektur saat ini harus masukan ke Repositori Persyaratan Arsitektur untuk manajemen melalui proses Manajemen Persyaratan.

Dalam setiap fase ADM yang relevan, arsitek harus mengidentifikasi jenis persyaratan yang harus dipenuhi oleh arsitektur, termasuk yang berlaku:
* Persyaratan fungsional
* Persyaratan non-fungsional

Saat menentukan persyaratan, arsitek harus mempertimbangkan:
* Asumsi untuk persyaratan
* Kendala untuk persyaratan
* Prinsip khusus domain yang mendorong persyaratan
* Kebijakan yang memengaruhi persyaratan
* Standar yang harus dipenuhi oleh persyaratan
* Pedoman organisasi untuk persyaratan
* Spesifikasi untuk persyaratan

Kiriman dalam fase ADM selanjutnya juga berisi pemetaan persyaratan desain, dan juga dapat menghasilkan jenis persyaratan baru (misalnya, persyaratan kesesuaian, rentang waktu implementasi)


### 16.5.3 Sumber Daya (Resources)
Dunia rekayasa persyaratan kaya dengan rekomendasi dan proses yang muncul untuk Manajemen Persyaratan. Standar TOGAF tidak mengamanatkan atau merekomendasikan proses atau alat khusus apa pun; itu hanya menyatakan apa yang harus dicapai oleh proses Manajemen Persyaratan yang efektif (yaitu, "persyaratan untuk persyaratan", jika Anda suka).

#### 16.5.3.1 Skenario Bisnis (Business Scenarios)
Teknik skenario bisnis adalah teknik yang tepat dan efektif untuk menemukan dan mendokumentasikan persyaratan bisnis. Skenario bisnis dijelaskan secara rinci dalam TOGAF® Panduan Seri: Skenario Bisnis.

#### 16.5.3.2 Alat Persyaratan (Requirements Tools)
Ada sejumlah besar, dan terus meningkat, alat Komersial Off-The-Shelf (COTS) yang tersedia untuk mendukung Manajemen Persyaratan, meskipun belum tentu dirancang untuk persyaratan arsitektur. Situs web Volere memiliki daftar alat persyaratan terkemuka yang sangat berguna (lihatwww.volere.co.uk/tools.htm).
***

# Bagian III:
# Pedoman dan Teknik ADM (ADM Guidelines and Techniques)

# Bab 17
# Pengantar Bagian III
Bab ini memberikan pengenalan pedoman dan teknik yang diberikan dalam Bagian III: Pedoman & Teknik ADM.2 

## 17.1 Pedoman Penyesuaian Proses ADM
Proses Metode Pengembangan Arsitektur (ADM) dapat diadaptasi untuk menangani sejumlah skenario penggunaan yang berbeda, termasuk gaya proses yang berbeda (misalnya, penggunaan iterasi) dan juga arsitektur spesialis tertentu (seperti keamanan). Panduan yang termasuk dalam bagian ini adalah sebagai berikut:

* Menerapkan Iterasi ke ADM (lihat Bab 18) membahas konsep iterasi dan menunjukkan strategi potensial untuk menerapkan konsep iterasi ke ADM
* Menerapkan ADM di Lanskap Arsitektur (lihat Bab 19) membahas berbagai jenis keterlibatan arsitektur yang mungkin terjadi pada berbagai tingkat perusahaan — bagian ini kemudian juga membahas bagaimana proses ADM dapat difokuskan untuk mendukung berbagai jenis keterlibatan

## 17.2 Teknik Pengembangan Arsitektur
Teknik berikut dijelaskan dalam Bagian III: Pedoman & Teknik ADM untuk mendukung tugas-tugas tertentu dalam ADM:
* Prinsip Arsitektur (lihat Bab 20)—prinsip untuk penggunaan dan penyebaran sumber daya TI di seluruh perusahaan — menjelaskan cara mengembangkan seperangkat aturan umum dan panduan untuk arsitektur yang sedang dikembangkan
* Manajemen Pemangku Kepentingan (lihat Bab 21) menjelaskan manajemen pemangku kepentingan, sebuah disiplin penting yang dapat digunakan oleh praktisi arsitektur yang sukses untuk mendapatkan dukungan untuk proyek mereka
* Pola Arsitektur (lihat Bab 22) memberikan panduan dalam menggunakan pola arsitektur
* Analisis Kesenjangan (lihat Bab 23) menjelaskan teknik yang dikenal sebagai analisis kesenjangan; itu banyak digunakan dalam TOGAF ADM untuk memvalidasi arsitektur yang sedang dikembangkan
* Teknik Perencanaan Migrasi (lihat Bab 24) menjelaskan sejumlah teknik untuk mendukung perencanaan migrasi di Fase E dan F
* Persyaratan Interoperabilitas (lihatBab 25) menjelaskan teknik untuk menentukan persyaratan interoperabilitas
* Penilaian Kesiapan Transformasi Bisnis (lihatBab 26) menjelaskan teknik untuk mengidentifikasi masalah transformasi bisnis
* Manajemen Risiko (lihatBab 27) menjelaskan teknik untuk mengelola risiko selama proyek arsitektur/transformasi bisnis
* Perencanaan Berbasis Kemampuan (lihatBab 28) menjelaskan teknik perencanaan berbasis kemampuan

## 17.3 Menggunakan Kerangka TOGAF dengan Gaya Arsitektur yang Berbeda
Kerangka TOGAF dirancang agar fleksibel dan dapat digunakan dengan berbagai gaya arsitektur. Informasi lebih lanjut dapat ditemukan di Panduan berikut:
* Mengintegrasikan Risiko dan Keamanan dalam TOGAF®Arsitektur Perusahaan
* TOGAF®Panduan Seri: Menggunakan TOGAF®Kerangka untuk Mendefinisikan dan Mengatur Arsitektur Berorientasi Layanan

Gaya arsitektur berbeda dalam hal fokus, bentuk, teknik, bahan, subjek, dan periode waktu. Beberapa gaya dapat dianggap modis, yang lain berfokus pada aspek tertentu dari Arsitektur Perusahaan. Standar TOGAF adalah kerangka umum yang dimaksudkan untuk digunakan di berbagai lingkungan. Ini adalah kerangka kerja yang fleksibel dan dapat diperluas yang dapat dengan mudah disesuaikan dengan sejumlah gaya arsitektur.

Lanskap Arsitektur suatu organisasi dapat diharapkan memuat karya arsitektur yang dikembangkan dalam banyak gaya arsitektur. Standar TOGAF memastikan bahwa kebutuhan setiap pemangku kepentingan ditangani secara tepat dalam konteks pemangku kepentingan lainnya dan Arsitektur Baseline.

Saat menggunakan standar TOGAF untuk mendukung gaya arsitektur tertentu, praktisi harus mempertimbangkan kombinasi fitur khas di mana arsitektur dilakukan atau diekspresikan. Sebagai langkah pertama, ciri khas suatu gaya harus diidentifikasi.

Misalnya, definisi Open Group untuk SOA mengidentifikasi fitur-fitur khusus berikut:
* Ini didasarkan pada desain layanan — yang mencerminkan aktivitas bisnis dunia nyata — yang terdiri dari proses bisnis perusahaan (atau antar perusahaan).
* Representasi layanan menggunakan deskripsi bisnis untuk menyediakan konteks (yaitu, proses bisnis, tujuan, aturan, kebijakan, antarmuka layanan, dan komponen layanan) dan mengimplementasikan layanan menggunakan orkestrasi layanan
* Ini menempatkan persyaratan unik pada infrastruktur — disarankan agar implementasi menggunakan standar terbuka untuk mewujudkan interoperabilitas dan transparansi lokasi
* Implementasi bersifat spesifik lingkungan — mereka dibatasi atau diaktifkan oleh konteks dan harus dijelaskan dalam konteks itu

Langkah kedua adalah menentukan bagaimana ciri-ciri khusus ini akan ditangani. Mengatasi gaya yang khas seharusnya tidak memerlukan perubahan signifikan pada kerangka TOGAF; melainkan harus menyesuaikan model, sudut pandang, dan alat yang digunakan oleh praktisi.

Dalam Fase B, Fase C, dan Fase D, praktisi diharapkan untuk memilih sumber daya arsitektur yang relevan, termasuk model, sudut pandang, dan alat, untuk mendeskripsikan domain arsitektur dengan tepat dan menunjukkan bahwa kekhawatiran pemangku kepentingan telah ditangani (lihat Bagian II, Bagian 7.3.1,Bagian 9.3.1,Bagian 10.3.1, DanBagian 11.3.1). Tergantung pada fitur khas, berbeda gaya arsitektural akan menambah elemen baru yang harus dideskripsikan, menonjolkan elemen yang ada, menyesuaikan notasi yang digunakan untuk mendeskripsikan arsitektur, dan memfokuskan arsitek pada beberapa pemangku kepentingan atau perhatian pemangku kepentingan.

Mengatasi fitur khas biasanya akan mencakup ekstensi ke Metamodel Konten Arsitektur dan penggunaan notasi khusus atau teknik pemodelan dan identifikasi sudut pandang. Apakah gaya tersebut dominan akan menentukan apakah perlu meninjau kembali Fase Awal dan membuat perubahan pada Kemampuan Arsitektur atau apakah dukungan untuk fitur pembeda dimungkinkan dalam lingkup pemilihan yang diharapkan dalam satu siklus ADM.

Model referensi khusus gaya dan model kematangan adalah alat yang umum digunakan yang mendukung seorang praktisi.

Selama masa pakai kerangka TOGAF, banyak gaya arsitektur telah dikembangkan untuk mengatasi masalah utama yang dihadapi para praktisi dan untuk menunjukkan bagaimana kerangka TOGAF dapat dibuat lebih relevan dalam konteks yang ditentukan.

Beberapa di antaranya telah dikembangkan oleh Forum Kelompok Terbuka dan Kelompok Kerja yang bekerja di bidang tertentu dan telah diterbitkan dalam Panduan, Buku Putih, dan Standar. Contohnya meliputi:

* TOGAF®Panduan Seri: Menggunakan TOGAF®Kerangka untuk Mendefinisikan dan Mengatur Arsitektur Berorientasi Layanan
* Mengintegrasikan Risiko dan Keamanan dalam TOGAF®Arsitektur Perusahaan

Beberapa di antaranya telah dikembangkan secara kolaboratif antara The Open Group dan badan lainnya. Contohnya meliputi:
* TOGAF®dan SABSA®Integrasi
* Mengintegrasikan TOGAF®Standar dengan BIAN Service Landscape
* Menjajaki Sinergi antar TOGAF®dan Frameworkx
* TOGAF®9 dan DoDAF 2.0

Perpustakaan TOGAF (lihat https://publications.opengroup.org/togaf-library) termasuk daftar dokumen yang terus berkembang yang memberikan saran dan panduan untuk penerapan kerangka TOGAF dalam konteks tertentu.

***
# Bab 18
# Menerapkan Iterasi ke ADM (Applying Iteration to the ADM)

# 18.1 Ikhtisar (Overview)

Representasi grafis dari TOGAF ADM, seperti yang ditunjukkan padaGambar 4-1, dan deskripsi fase ADM secara terpisah sesuai urutan di Bagian II, dapat dibaca untuk mengimplikasikan metodologi air terjun deterministik. Metode presentasi ini disediakan untuk tujuan mengkomunikasikan dengan cepat dasar-dasar pengembangan arsitektur dan siklus hidup arsitektur. Dalam praktiknya, dua konsep utama digunakan untuk mengelola kompleksitas pengembangan Arsitektur Perusahaan dan mengelola siklus hidupnya — iterasi dan level (lihatBab 19). Kedua konsep tersebut terkait erat.

ADM mendukung sejumlah konsep yang dicirikan sebagai iterasi. Pertama, iterasi menjelaskan proses keduanya menggambarkan Lanskap Arsitektur yang komprehensif melalui beberapa siklus ADM berdasarkan inisiatif individu yang terikat pada ruang lingkup Permintaan Pekerjaan Arsitektur. Kedua, iterasi menjelaskan proses integrasi pengembangan arsitektur dimana aktivitas yang dijelaskan dalam fase ADM berbeda berinteraksi untuk menghasilkan arsitektur terintegrasi. Untuk menggambarkan aktivitas dan output secara ringkas, iterasi terakhir ini dijelaskan secara berurutan. Ketiga, iterasi menjelaskan proses mengelola perubahan terhadap Kemampuan Arsitektur organisasi.

Iterasi untuk mengembangkan Lanskap Arsitektur yang komprehensif:
* Proyek akan dilaksanakan melalui seluruh siklus ADM, dimulai dengan Fase A
> Setiap siklus ADM akan diikat dengan Request for Architecture Work. Keluaran arsitektur akan mengisi Lansekap Arsitektur, baik memperluas lanskap yang dijelaskan, atau mengubah lanskap jika diperlukan.
* Proyek terpisah dapat mengoperasikan siklus ADM mereka sendiri secara bersamaan, dengan hubungan antara proyek yang berbeda
* Satu proyek dapat memicu dimulainya proyek lain
> Biasanya, ini digunakan saat inisiatif arsitektur tingkat tinggi mengidentifikasi peluang atau solusi yang memerlukan arsitektur lebih detail, atau saat proyek mengidentifikasi dampak lanskap di luar cakupan Permintaan Pekerjaan Arsitekturnya.

Iterasi dalam siklus ADM (Iterasi Pengembangan Arsitektur):
* Proyek dapat mengoperasikan beberapa fase ADM secara bersamaan
> Biasanya, ini digunakan untuk mengelola hubungan timbal balik antara Arsitektur Bisnis, Arsitektur Sistem Informasi, dan Arsitektur Teknologi.
* Proyek dapat berputar di antara fase-fase ADM, dalam siklus terencana yang mencakup beberapa fase Biasanya, ini digunakan untuk menyatu pada Arsitektur Target yang mendetail saat level yang lebih tinggi arsitektur tidak ada untuk menyediakan konteks dan kendala.
* Proyek dapat kembali ke fase sebelumnya untuk berputar kembali dan memperbarui produk kerja dengan informasi baru
> Biasanya, ini digunakan untuk menyatukan Roadmap Arsitektur yang dapat dieksekusi atau Rencana Implementasi dan Migrasi, ketika detail implementasi dan ruang lingkup perubahan memicu perubahan atau memprioritaskan kembali persyaratan pemangku kepentingan.

Iterasi untuk mengelola Kemampuan Arsitektur (Iterasi Kemampuan Arsitektur):
* Proyek mungkin memerlukan iterasi baru dari Fase Pendahuluan untuk (kembali) membangun aspek Kemampuan Arsitektur yang diidentifikasi dalam Fase A untuk menangani Permintaan Pekerjaan Arsitektur
* Proyek mungkin memerlukan iterasi baru dari Fase Awal untuk menyesuaikan Kemampuan Arsitektur organisasi sebagai hasil dari identifikasi persyaratan baru atau perubahan untuk Kemampuan Arsitektur sebagai hasil dari Permintaan Perubahan di Fase H

## 18.2 Siklus Iterasi (Iteration Cycles)
Siklus iterasi yang disarankan untuk TOGAF ADM ditunjukkan padaGambar 18-1, dan dapat digunakan untuk mengelompokkan aktivitas arsitektur terkait secara efektif untuk mencapai tujuan tertentu. Siklus iterasi ini direferensikan dalamBagian 18.3DanBagian 18.5.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/21a8034c-3e23-4ee6-90df-d66f28d79ec7)
Gambar 18-1 Siklus Iterasi

* **Kemampuan Arsitektur** iterasi mendukung penciptaan3dan evolusi Kemampuan Arsitektur yang diperlukan
> Ini termasuk mobilisasi awal aktivitas arsitektur untuk tujuan tertentu atau jenis keterlibatan arsitektur dengan menetapkan atau menyesuaikan pendekatan arsitektur, prinsip, ruang lingkup, visi, dan tata kelola.
* **Pengembangan Arsitektur** iterasi memungkinkan pembuatan konten arsitektur dengan bersepeda melalui, atau mengintegrasikan, fase Bisnis, Sistem Informasi, dan Arsitektur Teknologi
> Iterasi ini memastikan bahwa arsitektur dipertimbangkan secara keseluruhan. Dalam jenis tinjauan pemangku kepentingan iterasi biasanya lebih luas. Saat iterasi menyatu pada target, perluasan ke fase Peluang & Solusi dan Perencanaan Migrasi memastikan bahwa penerapan arsitektur dipertimbangkan saat arsitektur diselesaikan.
* **Perencanaan Transisi** iterasi mendukung pembuatan roadmap perubahan formal untuk arsitektur yang ditentukan
* **Tata Kelola Arsitektur** iterasi mendukung tata kelola aktivitas perubahan yang berkembang menuju Arsitektur Target yang ditentukan

## 18.3 Kelas Keterlibatan Arsitektur
Fungsi arsitektur atau organisasi layanan dapat dipanggil untuk membantu perusahaan dalam sejumlah konteks yang berbeda, karena arsitektur yang dikembangkan dapat berkisar dari ringkasan hingga detail, cakupan luas hingga sempit, dan kondisi saat ini hingga kondisi masa depan. Dalam konteks ini konsep iterasi harus digunakan dalam mengembangkan arsitektur.

Biasanya, ada tiga bidang keterlibatan untuk arsitek:
* I**dentifikasi Perubahan yang Diperlukan** : di luar konteks inisiatif perubahan apa pun, arsitektur dapat digunakan sebagai teknik untuk memberikan visibilitas kapabilitas TI guna mendukung pengambilan keputusan strategis dan penyelarasan eksekusi
* **Definisi Perubahan** : dimana perubahan telah diidentifikasi, arsitektur dapat digunakan sebagai teknik untuk mendefinisikan sifat dan tingkat perubahan secara terstruktur
> Dalam inisiatif perubahan skala besar, arsitektur dapat dikembangkan untuk memberikan Definisi Arsitektur yang terperinci untuk inisiatif perubahan yang dibatasi oleh ruang lingkup program atau portofolio.
* **Implementasi Perubahan**: arsitektur di semua tingkat perusahaan dapat digunakan sebagai teknik untuk menyediakan tata kelola desain untuk mengubah inisiatif dengan menyediakan visibilitas gambaran besar, menyediakan kendala struktural, dan menentukan kriteria untuk mengevaluasi keputusan teknis

Gambar 18-2 dan tabel berikut menunjukkan kelas keterlibatan Arsitektur Perusahaan.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/e679f2b3-fc50-4d87-a6b1-de4727769abc)

Masing-masing jenis keterlibatan arsitektur ini dijelaskan dalam tabel di bawah ini.
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/6f66c45e-fc0a-4a25-8c8d-ab33adde3ef9)
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/3e34443a-1c21-4d56-a08e-04009c9a2af7)
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/af40f77e-ee33-46b5-9278-1516580653f1)

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/7c79d269-78c3-4947-a5ab-efdb61790e0d)

Kelas keterlibatan arsitektur yang berbeda pada tingkat perusahaan yang berbeda akan membutuhkan fokus pada area tertentu, seperti yang ditunjukkan di bawah ini.
![image](https://github.com/nurkomarhidaya/Enterpri* * se-Architecture-EA-/assets/36031213/3a407895-aac1-452b-9753-7c78778daba2)
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/7e963dc0-98dc-4ab0-8d10-9444f73dd469)
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/6f08988b-0412-473e-8c79-8a97606696f8)

## 18.4 Pendekatan Pengembangan Arsitektur (_Approaches to Architecture Development_)
Dua pendekatan dapat diadopsi dalam ADM untuk pengembangan arsitektur:
* Dasar Pertama (_Baseline First:_): dalam gaya ini, penilaian lanskap dasar digunakan untuk mengidentifikasi area masalah dan peluang perbaikan
> Proses ini paling cocok bila baselinenya rumit, tidak dipahami dengan jelas, atau disepakati. Pendekatan ini umum di mana unit organisasi memiliki tingkat otonomi yang tinggi.
* Sasaran Pertama (_Target First_): dalam gaya ini, solusi target dijabarkan secara detail dan kemudian dipetakan kembali ke baseline, untuk mengidentifikasi aktivitas perubahan
> Proses ini cocok ketika negara target disetujui pada tingkat tinggi dan di mana perusahaan ingin secara efektif beralih ke model target

Biasanya, jika garis dasar dipahami secara luas, nilai yang lebih tinggi akan diperoleh dengan berfokus pada target terlebih dahulu kemudian garis dasar sejauh yang diperlukan untuk mengidentifikasi perubahan.

Dalam istilah praktis, tim arsitektur akan selalu memberikan pertimbangan informal pada baseline saat menganalisis target (dandan sebaliknya). Dalam situasi di mana baseline dan target diharapkan dipertimbangkan secara paralel oleh pemangku kepentingan, disarankan agar tim arsitektur memfokuskan prioritas pada satu keadaan untuk mempertahankan fokus dan konsistensi eksekusi.

## 18.5 Pertimbangan Iterasi (_Iteration Considerations_)
Beberapa siklus iterasi dapat dijalankan sekali, sedangkan yang lain memiliki jumlah siklus minimum alami. Untuk beberapa siklus iterasi, setiap iterasi mengikuti proses yang sama; di mana ada lebih dari satu iterasi dalam satu siklus, prosesnya sedikit berbeda untuk setiap iterasi.

Saat mempertimbangkan penggunaan siklus iterasi, perlu juga mempertimbangkan di mana menempatkan pos pemeriksaan yang sesuai dalam proses. Jika tingkat keterlibatan pemangku kepentingan yang diharapkan tinggi, mungkin masuk akal untuk melakukan pos pemeriksaan yang sangat sering namun informal untuk memastikan bahwa proses berjalan sesuai arah yang diinginkan. Jika pemangku kepentingan kurang terlibat, pos pemeriksaan mungkin lebih jarang tetapi lebih formal. Titik pemeriksaan pada penyelesaian setiap siklus iterasi, atau pada akhir beberapa siklus iterasi, adalah hal biasa.

### 18.5.1 Iterasi antar Siklus ADM (_Iteration between ADM Cycles_)
Setiap iterasi menyelesaikan siklus ADM pada satu tingkat Deskripsi Arsitektur. Pendekatan terhadap ADM ini menggunakan Fase F (Perencanaan Migrasi) untuk memulai proyek pengembangan arsitektur baru yang lebih detail. Pendekatan ini diilustrasikan dalamGambar 18-3. Jenis iterasi ini menyoroti perlunya arsitektur tingkat tinggi untuk memandu dan membatasi arsitektur yang lebih detail. Ini juga menyoroti bahwa Lanskap Arsitektur lengkap dikembangkan oleh beberapa iterasi ADM.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/d7d11f98-948c-4b74-9126-84ef69bd6d27)
Gambar 18-3 Contoh Hierarki Proses ADM

### 18.5.2 Iterasi dalam Siklus ADM
Setiap siklus iterasi melintasi beberapa fase TOGAF ADM. Tabel berikut menunjukkan pada tingkat tinggi fase mana yang harus diselesaikan untuk siklus iterasi mana, menunjukkan aktivitas yang merupakan inti (yaitu, fokus utama iterasi), aktivitas yang ringan (yaitu, fokus sekunder iterasi), dan kegiatan yang mungkin dilakukan secara informal (yaitu, beberapa kegiatan dapat dilakukan, tetapi tidak disebutkan secara eksplisit dalam ADM).

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/9b3c7582-2937-40dd-8eab-d7f4e4713d72)
Gambar 18-4 Aktivitas dengan Iterasi untuk Definisi Arsitektur Dasar Pertama

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/9e06f4fa-8300-4d72-a66d-6318eb95e2af)
Gambar 18-5 Aktivitas dengan Iterasi untuk Definisi Arsitektur Target Pertama

Siklus iterasi yang disarankan yang dipetakan ke fase TOGAF dijelaskan dalam tabel berikut:
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/ce0601fe-2b4e-4e33-b5e1-03dbfda61267)

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/8f14ed96-ebc3-4cbf-832f-e1236983dbab)
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/0b7c104f-0a84-497d-841d-2e1be21f008f)

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/e5237036-86f4-4abb-ad16-ad7bc56cc995)
![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/b7186445-2a57-46fb-847f-d7ea24948a31)


## 18.6 Kesimpulan (Conclusions)
Semua teknik ini adalah aplikasi ADM yang valid. Dikombinasikan bersama, mereka mewakili bagaimana ADM dapat digunakan dalam praktik. ADM harus selalu digunakan dalam proses berulang. Bagaimana proses ini dilakukan tergantung pada faktor organisasi. Faktor-faktor tertentu untuk dipertimbangkan meliputi:

* Formalitas dan sifat dari pos pemeriksaan proses yang ditetapkan dalam organisasi
> Apakah organisasi mengamanatkan bahwa kelompok kegiatan tertentu dilakukan di antara pos pemeriksaan? Apakah organisasi mengamanatkan bahwa kegiatan tertentu harus diselesaikan sebelum kegiatan lain dapat dilakukan ?
* Tingkat keterlibatan pemangku kepentingan yang diharapkan dalam proses
> Apakah pemangku kepentingan berharap untuk terlibat erat dalam pengembangan solusi, atau apakah mereka mengharapkan untuk melihat satu set lengkap hasil untuk ditinjau dan disetujui?
* Jumlah tim yang terlibat dan hubungan antara tim yang berbeda (The number of teams involved and the relationships between different teams)
> Apakah seluruh arsitektur dikembangkan oleh tim tertentu, atau apakah ada hierarki tim dengan hubungan tata kelola di antara mereka?
* Kematangan area solusi dan jumlah pengerjaan ulang dan penyempurnaan yang diharapkan diperlukan untuk sampai pada solusi yang dapat diterima (The maturity of the solution area and the expected amount of rework and refinement required to arrive at an acceptable solution )
> Bisakah solusi dicapai dalam sekali jalan, atau apakah itu memerlukan pembuktian konsep dan pekerjaan pembuatan prototipe yang ekstensif untuk mengembangkan hasil yang sesuai?
* Sikap terhadap risiko (Attitude to risk)
> Apakah budaya organisasi bereaksi negatif terhadap produk kerja setengah jadi yang diedarkan? Apakah budaya organisasi memerlukan solusi untuk dibuktikan dalam lingkungan percobaan sebelum dapat diimplementasikan untuk aplikasi arus utama?
* Kelas pertunangan (The class of engagement)
> Apa konteks pengembangan Enterprise Architecture?

***
# Bab 19
# Menerapkan ADM di Lanskap Arsitektur

## 19.1 Ikhtisar (Overview)

Dalam perusahaan tipikal, banyak arsitektur akan dijelaskan dalam Lanskap Arsitektur kapan saja. Beberapa arsitektur akan memenuhi kebutuhan yang sangat spesifik; yang lain akan lebih umum. Beberapa akan membahas detail; beberapa akan memberikan gambaran besar. Untuk mengatasi kompleksitas ini, standar TOGAF menggunakan konsep level dan Enterprise Continuum untuk menyediakan kerangka kerja konseptual untuk mengatur Lanskap Arsitektur. Konsep-konsep ini terkait erat dengan pengorganisasian konten aktual di Architecture Repository dan setiap partisi arsitektur yang dibahas di Bagian V.

## 19.2 Arsitektur Lansekap (Architecture Landscape)
Level menyediakan kerangka kerja untuk membagi Lanskap Arsitektur menjadi tiga tingkat perincian:

1. Arsitektur Strategis (Strategic Architecture) menyediakan kerangka pengorganisasian untuk aktivitas operasional dan perubahan dan memungkinkan penetapan arah pada tingkat eksekutif.
2. Arsitektur Segmen  (Segment Architecture) menyediakan kerangka kerja pengorganisasian untuk aktivitas operasional dan perubahan dan memungkinkan penetapan arah dan pengembangan roadmap arsitektur yang efektif pada tingkat program atau portofolio.
3. Arsitektur Kemampuan (Capability Architecture) menyediakan kerangka kerja pengorganisasian untuk aktivitas perubahan dan pengembangan peta jalan arsitektur yang efektif yang mewujudkan peningkatan kemampuan.

Gambar 19-1 menunjukkan ringkasan model klasifikasi untuk Arsitektur Lanskap.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/09b0f7de-6f37-457d-8488-2618b4cb87be)

Kontinuum Arsitektur menyediakan metode untuk membagi setiap tingkat Lansekap Arsitektur (lihat Bagian 35.4.1) dengan abstraksi. Ini menawarkan cara yang konsisten untuk mendefinisikan dan memahami aturan umum, representasi, dan hubungan dalam arsitektur, termasuk ketertelusuran dan hubungan derivasi. Kontinuum Arsitektur menunjukkan hubungan dari elemen dasar hingga arsitektur khusus organisasi, seperti yang ditunjukkan pada Gambar 19-2.

The Architecture Continuum adalah alat yang berguna untuk menemukan kesamaan dan menghilangkan redundansi yang tidak perlu.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/21ceaaac-df7d-4d5c-b128-24a2cdddfd60)

Levels dan Architecture Continuum menyediakan mekanisme komprehensif untuk menggambarkan dan mengklasifikasikan Landscape Arsitektur. Konsep-konsep ini dapat digunakan untuk mengatur Lanskap Arsitektur menjadi satu set arsitektur terkait dengan:

* Kompleksitas yang dapat dikelola untuk setiap arsitektur atau solusi individu
* Pengelompokan yang ditentukan
* Hirarki dan struktur navigasi yang ditentukan
* Proses, peran, dan tanggung jawab yang sesuai yang melekat pada setiap pengelompokan

Tidak ada model pengorganisasian definitif untuk arsitektur, karena setiap perusahaan harus mengadopsi model yang mencerminkan model operasinya sendiri.

## 19.3 Pengorganisasian Lanskap Arsitektur untuk Memahami Keadaan Perusahaan (Organizing the Architecture Landscape to Understand the State of the Enterprise)

Karakteristik berikut biasanya digunakan untuk mengatur Lanskap Arsitektur:

* **Luasnya (Breadth)** : area luas (materi pelajaran) umumnya merupakan karakteristik pengorganisasian utama untuk menggambarkan Lanskap Arsitektur

 Arsitektur secara fungsional didekomposisi menjadi hierarki bidang atau segmen subjek tertentu.

* **Kedalaman (Depth)**: dengan bidang studi yang lebih luas, detail yang lebih sedikit diperlukan untuk memastikan bahwa arsitektur memiliki ukuran dan kompleksitas yang dapat dikelola

Bidang materi pelajaran yang lebih spesifik umumnya akan mengizinkan (dan membutuhkan) arsitektur yang lebih rinci.

* **Waktu (Time)**: untuk keluasan dan kedalaman tertentu, suatu perusahaan dapat membuat Arsitektur Baseline dan sekumpulan Arsitektur Target yang merentang ke masa depan

Arsitektur yang lebih luas dan kurang rinci umumnya akan berlaku untuk jangka waktu yang lebih lama dan dapat memberikan visi untuk perusahaan yang membentang lebih jauh ke masa depan.

* **Kebaruan (Recency)**: terakhir, setiap tampilan arsitektur akan berkembang melalui siklus pengembangan yang akurasinya meningkat hingga akhirnya disetujui
Setelah persetujuan, arsitektur akan mulai berkurang akurasinya jika tidak dipelihara secara aktif. Dalam beberapa kasus kebaruan dapat digunakan sebagai faktor pengorganisasian untuk arsitektur bersejarah.


## 19.4 Mengembangkan Arsitektur di Berbagai Tingkat (Developing Architectures at Different Levels)

Bagian sebelumnya telah mengidentifikasi bahwa berbagai jenis arsitektur diperlukan untuk memenuhi kebutuhan pemangku kepentingan yang berbeda di berbagai tingkat organisasi. Setiap arsitektur biasanya tidak ada dalam isolasi dan karena itu harus berada dalam hierarki tata kelola. Luas, arsitektur ringkasan menetapkan arah untuk arsitektur yang sempit dan terperinci.

Sejumlah teknik dapat digunakan untuk menggunakan ADM sebagai proses yang mendukung hierarki arsitektur tersebut. Pada dasarnya ada dua strategi yang dapat diterapkan:

1. Arsitektur pada level yang berbeda dapat dikembangkan melalui iterasi dalam satu siklus proses ADM
2. Arsitektur pada level yang berbeda dapat dikembangkan melalui hirarki proses ADM, yang dijalankan secara bersamaan

Pada skala ekstrem, salah satu dari dua opsi ini dapat diadopsi sepenuhnya. Dalam praktiknya, seorang arsitek mungkin perlu memadukan elemen masing-masing agar sesuai dengan persyaratan yang tepat dari Permintaan Pekerjaan Arsitektur mereka. Masing-masing pendekatan ini dijelaskan dalam Bab 18.

***
# Bab 20
# Prinsip Arsitektur (Architecture Principles)

Bab ini menjelaskan prinsip-prinsip untuk digunakan dalam pengembangan Enterprise Architecture.

## 20.1 Pendahuluan (Introduction)
Prinsip adalah aturan dan pedoman umum, yang dimaksudkan untuk bertahan lama dan jarang diubah, yang menginformasikan dan mendukung cara yang ditetapkan organisasi untuk memenuhi misinya.

Pada gilirannya, prinsip mungkin hanyalah salah satu elemen dalam sekumpulan ide terstruktur yang secara kolektif menentukan dan memandu organisasi, dari nilai hingga tindakan dan hasil.

Tergantung pada organisasinya, prinsip-prinsip dapat ditetapkan dalam domain yang berbeda dan pada tingkat yang berbeda. Dua domain kunci menginformasikan pengembangan dan pemanfaatan arsitektur:

* Prinsip Perusahaan (Enterprise Principles) memberikan dasar untuk pengambilan keputusan di seluruh perusahaan, dan menginformasikan bagaimana organisasi mulai memenuhi misinya

Prinsip-prinsip tersebut umumnya ditemukan sebagai sarana untuk menyelaraskan pengambilan keputusan di seluruh organisasi. Secara khusus, mereka adalah elemen kunci dalam strategi Tata Kelola Arsitektur yang sukses (lihatBab 44).

Dalam domain yang luas dari prinsip-prinsip perusahaan, adalah umum untuk memiliki prinsip anak perusahaan dalam bisnis atau unit organisasi. Contohnya termasuk TI, SDM, operasi domestik, atau operasi luar negeri. Prinsip-prinsip ini memberikan dasar untuk pengambilan keputusan dalam domain anak perusahaan dan akan menginformasikan pengembangan arsitektur dalam domain tersebut. Perawatan harus diambil untuk memastikan bahwa prinsip-prinsip yang digunakan untuk menginformasikan pengembangan arsitektur selaras dengan konteks organisasi Kemampuan Arsitektur.


* Prinsip Arsitektur (Architecture Principles) seperangkat prinsip yang berhubungan dengan pekerjaan arsitektur

Mereka mencerminkan tingkat konsensus di seluruh perusahaan, dan mewujudkan semangat dan pemikiran prinsip-prinsip perusahaan yang ada. Prinsip Arsitektur mengatur proses arsitektur, yang memengaruhi pengembangan, pemeliharaan, dan penggunaan Arsitektur Perusahaan.

Merupakan hal yang umum untuk memiliki kumpulan prinsip yang membentuk hierarki, di mana prinsip segmen akan diinformasikan oleh, dan dijabarkan, prinsip di tingkat perusahaan. Prinsip Arsitektur akan diinformasikan dan dibatasi oleh prinsip perusahaan.

Prinsip Arsitektur dapat menyatakan kembali panduan perusahaan lain dalam istilah dan bentuk yang secara efektif memandu pengembangan arsitektur.
Sisa dari bagian ini membahas secara eksklusif Prinsip Arsitektur.


## 20.2 Karakteristik Prinsip Arsitektur (Characteristics of Architecture Principles)
Prinsip Arsitektur menentukan aturan umum yang mendasari dan pedoman untuk penggunaan dan penyebaran semua sumber daya dan aset TI di seluruh perusahaan. Mereka mencerminkan tingkat konsensus di antara berbagai elemen perusahaan, dan menjadi dasar untuk membuat keputusan TI di masa mendatang.

Setiap Prinsip Arsitektur harus secara jelas terkait kembali ke tujuan bisnis dan penggerak arsitektur utama.


## 20.3 Komponen Prinsip Arsitektur (Components of Architecture Principles)
Sangat berguna untuk memiliki cara standar dalam mendefinisikan prinsip. Selain pernyataan definisi, setiap prinsip harus memiliki pernyataan rasional dan implikasi terkait, baik untuk mempromosikan pemahaman dan penerimaan prinsip itu sendiri, dan untuk mendukung penggunaan prinsip dalam menjelaskan dan membenarkan mengapa keputusan tertentu dibuat.

Templat yang direkomendasikan diberikan di Tabel 20-1.

![image](https://github.com/nurkomarhidaya/Enterprise-Architecture-EA-/assets/36031213/327572cf-438a-4475-9e39-a4fb6131e361)

Tabel 20-1 Format yang Direkomendasikan untuk Menentukan Prinsip

## 20.4 Mengembangkan Prinsip Arsitektur (Developing Architecture Principles)
Prinsip Arsitektur biasanya dikembangkan oleh Arsitek Perusahaan, bersama dengan pemangku kepentingan utama, dan disetujui oleh Dewan Arsitektur.

Prinsip Arsitektur akan diinformasikan oleh prinsip di tingkat perusahaan, jika ada.

Prinsip Arsitektur harus dapat dilacak dengan jelas dan diartikulasikan dengan jelas untuk memandu pengambilan keputusan. Mereka dipilih untuk memastikan keselarasan arsitektur dan implementasi Arsitektur Target dengan strategi dan visi bisnis.

Secara khusus, pengembangan Prinsip Arsitektur biasanya dipengaruhi oleh hal-hal berikut:
* **Misi dan rencana perusahaan (Enterprise mission and plans:)**: misi, rencana, dan infrastruktur organisasi perusahaan
* **Inisiatif strategis perusahaan (Enterprise strategic initiatives:)**: karakteristik perusahaan — kekuatan, kelemahan, peluang, dan ancamannya — dan inisiatif seluruh perusahaan saat ini (seperti peningkatan proses dan manajemen mutu)
* **Kendala eksternal (External constraints:)**: faktor pasar (persyaratan waktu ke pasar, harapan pelanggan, dll.); perundang-undangan yang ada dan potensial
* **Sistem dan teknologi saat ini (Current systems and technology)**: kumpulan sumber daya informasi yang digunakan dalam perusahaan, termasuk dokumentasi sistem, inventaris peralatan, diagram konfigurasi jaringan, kebijakan, dan prosedur
* **Tren industri yang muncul (Emerging industry trends)**: prediksi tentang faktor ekonomi, politik, teknis, dan pasar yang mempengaruhi lingkungan perusahaan

### 20.4.1 Kualitas Prinsip (Qualities of Principles)
Hanya memiliki pernyataan tertulis yang disebut prinsip tidak berarti bahwa prinsip itu baik, meskipun semua orang setuju dengannya.

Serangkaian prinsip yang baik akan dibangun dalam keyakinan dan nilai-nilai organisasi dan dinyatakan dalam bahasa yang dipahami dan digunakan oleh bisnis. Prinsip harus sedikit jumlahnya, berorientasi pada masa depan, dan didukung dan diperjuangkan oleh manajemen senior. Mereka memberikan dasar yang kuat untuk membuat keputusan arsitektur dan perencanaan, membingkai kebijakan, prosedur, dan standar, dan mendukung penyelesaian situasi yang kontradiktif. Serangkaian prinsip yang buruk akan segera menjadi tidak digunakan, dan arsitektur, kebijakan, dan standar yang dihasilkan akan tampak sewenang-wenang atau mementingkan diri sendiri, sehingga kurang kredibilitas. Pada dasarnya, prinsip mendorong perilaku.

Ada lima kriteria yang membedakan seperangkat prinsip yang baik:
1. Dapat dimengerti (Understandable): prinsip dasar dapat dengan cepat dipahami dan dipahami oleh individu di seluruh organisasi

Maksud dari prinsip tersebut jelas dan tidak ambigu, sehingga pelanggaran baik disengaja maupun tidak dapat diminimalkan.

2. Kokoh (Robust): memungkinkan keputusan berkualitas baik tentang arsitektur dan rencana yang akan dibuat, dan kebijakan dan standar yang dapat diterapkan akan dibuat

Setiap prinsip harus cukup definitif dan tepat untuk mendukung pengambilan keputusan yang konsisten dalam situasi yang kompleks dan berpotensi kontroversial.

3. Menyelesaikan (Complete): setiap prinsip berpotensi penting yang mengatur pengelolaan informasi dan teknologi untuk organisasi didefinisikan — prinsip mencakup setiap situasi yang dirasakan

4. Konsisten (Consistent): kepatuhan yang ketat terhadap satu prinsip mungkin memerlukan penafsiran yang longgar terhadap prinsip lain

Serangkaian prinsip harus diungkapkan dengan cara yang memungkinkan keseimbangan interpretasi. Prinsip tidak boleh bertentangan sampai pada titik di mana berpegang pada satu prinsip akan melanggar semangat yang lain. Setiap kata dalam pernyataan prinsip harus dipilih dengan hati-hati untuk memungkinkan interpretasi yang konsisten namun fleksibel.

5. Stabil (Stable): prinsip harus bertahan, namun mampu mengakomodasi perubahan

Proses amandemen harus ditetapkan untuk menambah, menghapus, atau mengubah prinsip-prinsip setelah mereka diratifikasi pada awalnya.

## 20.5 Menerapkan Prinsip Arsitektur (Applying Architecture Principles)
Prinsip Arsitektur digunakan untuk menangkap kebenaran mendasar tentang bagaimana perusahaan akan menggunakan dan menyebarkan sumber daya dan aset TI. Prinsip-prinsip tersebut digunakan dalam beberapa cara yang berbeda:

1. Untuk menyediakan kerangka kerja di mana perusahaan dapat mulai membuat keputusan sadar tentang Arsitektur Perusahaan dan proyek yang mengimplementasikan Arsitektur Perusahaan target
2. Sebagai panduan untuk menetapkan kriteria evaluasi yang relevan, sehingga memberikan pengaruh yang kuat pada pemilihan produk, solusi, atau arsitektur solusi pada tahap selanjutnya dalam mengelola kepatuhan terhadap Arsitektur Perusahaan
3. Sebagai driver untuk menentukan persyaratan fungsional dari arsitektur
4. Sebagai masukan untuk menilai implementasi yang ada dan portofolio strategis, untuk kesesuaian dengan arsitektur yang ditetapkan; penilaian ini akan memberikan wawasan berharga tentang aktivitas transisi yang diperlukan untuk mengimplementasikan arsitektur, untuk mendukung tujuan dan prioritas bisnis
5. Pernyataan Rasional dalam Prinsip Arsitektur menyoroti nilai bisnis dari implementasi yang konsisten dengan prinsip dan memberikan panduan untuk keputusan yang sulit dengan penggerak atau tujuan yang bertentangan
6. Pernyataan Implikasi dalam Prinsip Arsitektur memberikan garis besar tugas utama, sumber daya, dan potensi biaya bagi perusahaan untuk mengikuti prinsip tersebut; mereka juga memberikan masukan berharga untuk prakarsa transisi dan kegiatan perencanaan di masa depan
7. Mendukung kegiatan Tata Kelola Arsitektur dalam hal:
* — Memberikan "pendukung" untuk penilaian Kepatuhan Arsitektur standar di mana beberapa interpretasi diperbolehkan atau diperlukan
* — Mendukung keputusan untuk memulai permintaan dispensasi di mana implikasi dari amandemen arsitektur tertentu tidak dapat diselesaikan dalam prosedur operasi lokal

Prinsip saling terkait, dan perlu diterapkan sebagai satu set.

Prinsip terkadang akan bersaing; misalnya, prinsip "aksesibilitas" dan "keamanan" cenderung bertentangan dengan keputusan. Setiap prinsip harus dipertimbangkan dalam konteks "semua hal lain dianggap sama".

Kadang-kadang keputusan akan diperlukan untuk prinsip mana yang akan diutamakan pada masalah tertentu. Alasan untuk keputusan tersebut harus selalu didokumentasikan.

Reaksi umum saat pertama kali membaca sebuah prinsip adalah "ini sudah jelas dan tidak perlu didokumentasikan". Fakta bahwa suatu prinsip tampak jelas dengan sendirinya tidak berarti bahwa pedoman dalam suatu prinsip diikuti. Memiliki prinsip yang tampak jelas membantu memastikan bahwa keputusan benar-benar mengikuti hasil yang diinginkan.

Meskipun hukuman khusus tidak ditentukan dalam deklarasi prinsip, pelanggaran prinsip umumnya menyebabkan masalah operasional dan menghambat kemampuan organisasi untuk memenuhi misinya.

## 20.6 Kumpulan Contoh Prinsip Arsitektur (Example Set of Architecture Principles)
Terlalu banyak prinsip dapat mengurangi fleksibilitas arsitektur. Banyak organisasi lebih suka mendefinisikan prinsip tingkat tinggi saja, dan membatasi jumlahnya antara 10 dan 20.

Contoh berikut mengilustrasikan konten khas dari seperangkat Prinsip Arsitektur, dan format yang direkomendasikan untuk mendefinisikannya, seperti yang dijelaskan di atas.

### 20.6.1 Prinsip Bisnis (Business Principles)

* Prinsip 1: Keutamaan Prinsip (Primacy of Principles)

Pernyataan	: Prinsip-prinsip manajemen informasi ini berlaku untuk semua organisasi dalam perusahaan.

Dasar Rasional	: Satu-satunya cara kita dapat memberikan tingkat kualitas informasi yang konsisten dan terukur kepada para pembuat keputusan adalah jika semua organisasi mematuhi prinsip-prinsip tersebut.

Implikasi 	: 
1. Tanpa prinsip ini, pengecualian, favoritisme, dan ketidakkonsistenan akanmerusak pengelolaan informasi dengan cepat
2. Inisiatif manajemen informasi tidak akan dimulai sampai merekadiperiksa untuk memenuhi prinsip-prinsip
3. Konflik dengan prinsip akan diselesaikan dengan mengubah kerangka inisiatif


* Prinsip 2: Maksimalkan Manfaat bagi Perusahaan (Maximize Benefit to the Enterprise)

Pernyataan		: Keputusan manajemen informasi dibuat untuk memberikan manfaat maksimal bagi perusahaan secara keseluruhan.

Dasar Rasional		: Prinsip ini mewujudkan “pelayanan di atas diri sendiri”. Keputusan yang dibuat dari perspektif seluruh perusahaan memiliki nilai jangka panjang yang lebih besar daripada keputusan yang dibuat dari perspektif organisasi tertentu. Pengembalian maksimum aktif
investasi membutuhkan keputusan manajemen informasi untuk dipatuhi penggerak dan prioritas di seluruh perusahaan. Tidak ada kelompok minoritas yang akan mengurangi manfaat keseluruhan. Namun, prinsip ini tidak akan menghalangi apapun kelompok minoritas untuk menyelesaikan pekerjaannya.

Implikasi	:
1. Mencapai manfaat maksimal di seluruh perusahaan akan membutuhkan perubahan dalam cara kita merencanakan dan mengelola informasi — teknologi saja tidak akan menghasilkan tentang perubahan ini
2. Beberapa organisasi mungkin harus mengakui preferensi mereka sendiri untuk manfaat yang lebih besar dari seluruh perusahaan
3. Prioritas pengembangan aplikasi harus ditetapkan oleh keseluruhan perusahaan untuk seluruh perusahaan
4. Komponen aplikasi harus dibagikan di seluruh organisasi batasan
5. Inisiatif manajemen informasi harus dilakukan sesuai dengan rencana perusahaan
6. Organisasi individu harus mengejar manajemen informasi
7. inisiatif yang sesuai dengan cetak biru dan prioritas yang ditetapkan oleh
8. perusahaan. Rencana akan diubah sesuai kebutuhan.
9. Saat kebutuhan muncul, prioritas harus disesuaikan; sebuah forum dengan komprehensif
10. perwakilan perusahaan harus membuat keputusan ini


* Prinsip 3: Manajemen Informasi adalah Urusan Semua Orang (Information Management is Everybody’s Business)
Pernyataan	: Semua organisasi dalam perusahaan berpartisipasi dalam keputusan manajemen informasi yang diperlukan untuk mencapai tujuan bisnis.

Rasional	: Pengguna informasi adalah pemangku kepentingan utama, atau pelanggan, dalam penerapan teknologi untuk memenuhi kebutuhan bisnis. Untuk memastikan informasi manajemen selaras dengan bisnis, semua organisasi dalam perusahaan harus terlibat dalam semua aspek lingkungan informasi. Bisnis ahli dari seluruh perusahaan dan staf teknis yang bertanggung jawab mengembangkan dan mempertahankan lingkungan informasi perlu datang bersama sebagai tim untuk bersama-sama menentukan tujuan dan sasaran TI.

Implikasi	:
1. Untuk beroperasi sebagai sebuah tim, setiap pemangku kepentingan, atau pelanggan, perlu menerima tanggung jawab untuk mengembangkan lingkungan informasi
1. Komitmen sumber daya akan diperlukan untuk menerapkan prinsip ini


* Prinsip 4: Kelangsungan Bisnis (Business Continuity)
Pernyataan	: Operasi perusahaan dipertahankan meskipun ada gangguan sistem.

Rasional	: Saat operasi sistem menjadi lebih menyebar, kita menjadi lebih bergantung padanya; oleh karena itu, kita harus mempertimbangkan keandalan sistem tersebut secara menyeluruh desain dan penggunaan mereka. Tempat bisnis di seluruh perusahaan harus disediakan dengan kemampuan untuk melanjutkan fungsi bisnis mereka terlepas dari peristiwa eksternal. Kegagalan perangkat keras, bencana alam, dan kerusakan data tidak diperbolehkan untuk  mengganggu atau menghentikan kegiatan perusahaan. Perusahaan fungsi bisnis harus mampu beroperasi pada informasi alternatif mekanisme pengiriman.

Implikasi	:
1. Ketergantungan pada aplikasi sistem bersama mengamanatkan bahwa risiko gangguan bisnis harus ditetapkan terlebih dahulu dan dikelola Manajemen termasuk tetapi tidak terbatas pada tinjauan berkala, pengujian untuk kerentanan dan keterpaparan, atau merancang layanan mission-critical untuk
memastikan kelangsungan fungsi bisnis melalui redundan atau alternatif kemampuan.
1. Pemulihan, redundansi, dan pemeliharaan harus ditangani diwak tu desain
1. Aplikasi harus dinilai untuk kekritisan dan dampak pada misi perusahaan, untuk menentukan tingkat kontinuitas diperlukan dan rencana pemulihan yang sesuai apa yang diperlukan



* Prinsip 5: Aplikasi Penggunaan Umum (Common Use Applications)
Pernyataan	: Pengembangan aplikasi yang digunakan di seluruh perusahaan lebih disukai daripada pengembangan aplikasi serupa atau duplikat yang hanya disediakan untuk suatu organisasi tertentu.

Rasional	: Kemampuan duplikat mahal dan memperbanyak data yang bertentangan.

Implikasi	:
1. Organisasi yang bergantung pada kemampuan yang tidak melayani seluruh perusahaan harus berubah menjadi pengganti di seluruh perusahaan
kemampuan; ini akan membutuhkan pembentukan dan kepatuhan terhadap suatu kebijakan membutuhkan ini
1. Organisasi tidak akan diizinkan untuk mengembangkan kemampuan mereka sendiri penggunaan yang mirip/duplikat dengan kemampuan seluruh perusahaan; di dalam cara, pengeluaran sumber daya yang langka untuk mengembangkan dasarnya sama kemampuan dengan cara yang sedikit berbeda akan berkurang
1. Data dan informasi yang digunakan perusahaan untuk mendukung pengambilan keputusan akan distandarisasi ke tingkat yang jauh lebih besar dari sebelumnya.
 
Hal ini dikarenakan semakin kecil kemampuan organisasi yang dihasilkan data yang berbeda (yang tidak dibagi di antara organisasi lain) akan digantikan oleh kapabilitas seluruh perusahaan. Dorongan untuk menambah serangkaian kapabilitas di seluruh perusahaan mungkin berasal dari organisasi membuat kasus yang meyakinkan untuk nilai data / informasi sebelumnya diproduksi oleh kemampuan organisasinya, tetapi hasilnya kapabilitas akan menjadi bagian dari sistem seluruh perusahaan, dan data yang dihasilkannya akan dibagikan ke seluruh perusahaan.


* Prinsip 6: Orientasi Layanan (Service Orientation)
Pernyataan	: Arsitektur didasarkan pada desain layanan yang mencerminkan aktivitas bisnis dunia nyata yang terdiri dari bisnis perusahaan (atau antar perusahaan). proses.

Rasional	: Orientasi layanan memberikan kelincahan perusahaan dan Aliran Informasi Tanpa Batas.

Implikasi:
1. Representasi layanan menggunakan deskripsi bisnis untuk menyediakan konteks (yaitu, proses bisnis, tujuan, aturan, kebijakan, antarmuka layanan, dan layanan).
komponen) dan mengimplementasikan layanan menggunakan orkestrasi layanan
1. Orientasi layanan menempatkan persyaratan unik pada infrastruktur, dan implementasi harus menggunakan standar terbuka untuk mewujudkan interoperabilitas dan transparansi lokasi
1. Implementasi bersifat spesifik lingkungan; mereka dibatasi atau diaktifkan oleh konteks dan harus dijelaskan dalam konteks itu
1. Tata kelola representasi dan implementasi layanan yang kuat adalah diperlukan
1. Diperlukan "Uji Litmus", yang menentukan "pelayanan yang baik".


* Prinsip 7: Kepatuhan terhadap Hukum (Compliance with Law)
Pernyataan	: Proses manajemen informasi perusahaan mematuhi semua undang-undang, kebijakan, dan peraturan yang relevan.
Rasional	: Kebijakan perusahaan adalah untuk mematuhi hukum, kebijakan, dan peraturan. Ini tidak akan menghalangi perbaikan proses bisnis yang mengarah pada perubahan kebijakan dan peraturan.

Implikasi:
1. Perusahaan harus berhati-hati untuk mematuhi undang-undang, peraturan, dan kebijakan eksternal mengenai pengumpulan, penyimpanan, dan pengelolaan data
1. Pendidikan dan akses ke aturan Efisiensi, kebutuhan, dan akal sehat bukanlah satu-satunya pendorong. Perubahan dalam hukum dan perubahan peraturan dapat mendorong perubahan dalam proses kita atau aplikasi.


* Prinsip 8: Tanggung Jawab TI (IT Responsibility)
Pernyataan	: Organisasi TI bertanggung jawab untuk memiliki dan menerapkan proses dan infrastruktur TI yang memungkinkan solusi untuk memenuhi persyaratan yang ditentukan pengguna fungsionalitas, tingkat layanan, biaya, dan waktu pengiriman.

Dasar Rasional	: Menyelaraskan harapan secara efektif dengan kemampuan dan biaya sehingga semua proyek hemat biaya. Solusi yang efisien dan efektif memiliki biaya yang masuk akal dan jelas manfaat.

Implikasi	:
1. Sebuah proses harus dibuat untuk memprioritaskan proyek
1. Fungsi TI harus mendefinisikan proses untuk mengelola unit bisnis harapan
1. Model data, aplikasi, dan teknologi harus dibuat agar memungkinkan solusi kualitas terintegrasi dan untuk memaksimalkan hasil

* Prinsip 9: Perlindungan Kekayaan Intelektual (Protection of Intellectual Property)

Pernyataan	: Kekayaan Intelektual (IP) perusahaan harus dilindungi. Perlindungan ini harus tercermin dalam arsitektur, implementasi, dan tata kelola TI proses.

Rasional	: Sebagian besar IP perusahaan dihosting di domain TI.

Implikasi:
1. Sementara perlindungan aset IP adalah urusan semua orang, sebagian besar perlindungan sebenarnya diimplementasikan dalam domain TI — bahkan kepercayaan pada non-TI proses dapat dikelola oleh proses TI (email, catatan wajib, dll.)
1. Kebijakan keamanan, yang mengatur aktor manusia dan TI, akan diperlukan untuk itu secara substansial dapat meningkatkan perlindungan IP; ini harus mampu keduanya menghindari kompromi dan mengurangi kewajiban
1. Sumber daya tentang kebijakan semacam itu dapat ditemukan di SANS Institute (lihat [www.sans.org/security-resources/policies](http://www.sans.org/security-resources/policies))

### 20.6.2 Prinsip Data (Data Principles)
####  Prinsip 10 : Data adalah Aset (Data is an Asset)


### 20.6.3 Prinsip Penerapan (Application Principles)

### 20.6.4 Prinsip Teknologi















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
* ■ Control Objectives for Information and Related Technology (COBIT®), Version 4.0, IT Governance Institute, 2005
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

