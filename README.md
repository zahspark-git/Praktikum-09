# Praktikum-09 (Implementasi Konsep Polimorfisme pada C++, Java, dan PHP)
**Universitas Muhammadiyah Sukabumi (Pemrograman Berorientasi Objek)**

## IDENTITAS
* **Nama:** Azizah Hadiqatul Islam
* **NIM:** 2530521001
* **Prodi:** S1 Teknik Informatika
* **Fakultas:** Fakultas Sains dan Teknologi
* **Kampus:** Universitas Muhammadiyah Sukabumi

## 1. DESKRIPSI SINGKAT
Proyek ini berisi implementasi konsep Polimorfisme (method overriding dan dynamic dispatch) pada Pemrograman Berorientasi Objek menggunakan tiga bahasa pemrograman: C++, Java, dan PHP. Setiap program mendemonstrasikan kelas induk (Hewan) dan kelas-kelas turunannya (Kucing, Anjing, Ayam) yang menimpa (override) method suara() sehingga menghasilkan keluaran berbeda saat dipanggil secara polimorfik melalui tipe/referensi kelas induk.

## 2. STRUKTUR FOLDER & FILE
`C:\xampp\htdocs\Praktikum-09\`
* `polimorfisme.cpp` : Implementasi polimorfisme menggunakan bahasa C++.
* `polimorfisme.exe` : File executable hasil kompilasi polimorfisme.cpp (g++).
* `Main.java` : Implementasi polimorfisme menggunakan bahasa Java.
* `*.class` : File bytecode hasil kompilasi Main.java (Hewan.class, Kucing.class, Anjing.class, Ayam.class, Main.class).
* `polimorfisme.php` : Implementasi polimorfisme menggunakan bahasa PHP 8+.
* `README.md` : Dokumentasi singkat penggunaan proyek.

## 3. PRASYARAT / TOOLS YANG PERLU DIINSTAL
* **Visual Studio Code** (beserta extension *C/C++* dan *Extension Pack for Java* dari Microsoft untuk penulisan kode & dekompilasi `.class`).
* **MSYS2** (`g++` untuk mengompilasi `polimorfisme.cpp`).
* **Microsoft OpenJDK 21** (`javac` dan `java` untuk mengompilasi serta menjalankan `Main.java`).
* **XAMPP** (modul **Apache** untuk menjalankan `polimorfisme.php` melalui server lokal `localhost`).

## 4. CARA MENJALANKAN
1. Pastikan seluruh file berada di folder `C:\xampp\htdocs\Praktikum-09\`.
2. **C++** (melalui Terminal VS Code / PowerShell):
   * Kompilasi : `g++ polimorfisme.cpp -o polimorfisme.exe`
   * Eksekusi : `.\polimorfisme.exe`
3. **Java** (melalui Terminal VS Code / PowerShell):
   * Kompilasi : `javac Main.java`
   * Eksekusi : `java Main`
4. **PHP** (melalui Browser & XAMPP):
   * Buka XAMPP Control Panel dan jalankan modul **Apache**.
   * Buka browser dan akses: `http://localhost/Praktikum-09/polimorfisme.php`

## 5. RINGKASAN PERILAKU POLIMORFISME (SIMULASI)
* Kelas Induk (Hewan) : Method suara() default -> "Suara hewan"
* Kucing : Override suara() -> "Meong!"
* Anjing : Override suara() -> "Guk guk!"
* Ayam : Override suara() -> "Kukuruyuk!"