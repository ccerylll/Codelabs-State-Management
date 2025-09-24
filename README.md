Pada repository ini terdapat dua contoh kode Flutter yang sama-sama menampilkan sebuah counter, tetapi menggunakan pendekatan state management yang berbeda. Perbandingan ini bertujuan untuk memperlihatkan bagaimana pemilihan teknik pengelolaan state dapat memengaruhi skalabilitas dan kemudahan pemeliharaan aplikasi.

File pertama menggunakan pendekatan **ephemeral state** atau **local state** dengan `setState`. Pada contoh ini, nilai counter disimpan langsung di dalam sebuah `StatefulWidget`, dan setiap perubahan dilakukan dengan memanggil `setState`. Cara ini sederhana dan sangat cocok digunakan untuk kasus kecil atau state yang hanya digunakan dalam satu widget. Namun, jika aplikasi semakin kompleks, seperti membutuhkan autentikasi pengguna, keranjang belanja, atau data yang digunakan di banyak halaman, pendekatan ini cepat menjadi sulit dikelola karena data harus terus-menerus dipassing antar widget.

File kedua menggunakan pendekatan **app-wide state management** dengan **ScopedModel**. Pada contoh ini, state counter disimpan di dalam sebuah model terpisah (`CounterModel`) yang dapat diakses oleh banyak widget melalui `ScopedModelDescendant`. Setiap kali data berubah, model akan memberi notifikasi ke widget-widget terkait untuk melakukan rebuild. Pendekatan ini lebih terstruktur karena memisahkan logika bisnis dari UI dan memungkinkan state untuk digunakan di seluruh bagian aplikasi tanpa harus mengoper data secara manual melalui konstruktor.

## Kelebihan App State Management
Penggunaan app-wide state management seperti ScopedModel, Provider, atau Bloc membawa sejumlah keuntungan penting untuk aplikasi yang lebih besar, antara lain:
- Konsistensi Data: Data seperti status login atau isi keranjang belanja tetap konsisten di seluruh aplikasi tanpa perlu disinkronisasi manual.
- Pemeliharaan Lebih Mudah: Logika bisnis terpisah dari tampilan sehingga kode lebih terorganisir dan lebih mudah dipahami.
- Reusability: State dapat digunakan kembali di berbagai widget tanpa harus menulis ulang logika.
- Dukungan untuk Fitur Global: Cocok untuk kebutuhan global seperti autentikasi, tema, bahasa, notifikasi, hingga sinkronisasi real-time.
- Kemudahan Pengujian: Dengan memisahkan state dari UI, pengujian unit dan integrasi menjadi lebih sederhana dan dapat diandalkan.
- Skalabilitas: Aplikasi dapat berkembang lebih besar dengan tetap menjaga struktur kode yang rapi dan terukur.

Kesimpulannya, `setState` adalah solusi cepat untuk kasus kecil, tetapi untuk aplikasi yang berkembang besar, penggunaan state management global seperti ScopedModel (atau yang lebih modern seperti Provider, Riverpod, atau Bloc) sangat disarankan agar aplikasi lebih terstruktur, konsisten, mudah diuji, dan siap dikembangkan lebih lanjut.
