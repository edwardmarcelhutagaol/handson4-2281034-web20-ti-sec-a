# Jawaban Week 3 Lab

## Latihan 1

### Eksperimen 1: Singleton
- **HashCode di OrderService:** Sama dengan hashCode di UserService (nilai sama, misalnya keduanya mencetak angka yang identik).
- **HashCode di UserService:** Sama dengan hashCode di OrderService.
- **Apakah hashCode nya SAMA?** Ya, sama.
- **Kesimpulan:** OrderService dan UserService mendapat objek NotificationService yang **sama**. Ini membuktikan bahwa default scope Bean adalah **singleton**.

### Eksperimen 2: Dua Implementasi
- **Apakah berhasil start tanpa @Primary?** Tidak. Spring gagal start karena ada 2 Bean yang mengimplementasikan `NotificationService` (EmailNotificationService dan SmsNotificationService), sehingga terjadi error *"expected single matching bean but found 2"*.
- **Error message (jika gagal):** Kira-kira: `NoUniqueBeanDefinitionException` / "required a single bean, but 2 were found: emailNotificationService, smsNotificationService".
- **Setelah @Primary:** Berhasil start. Bean yang dipakai adalah `EmailNotificationService` (karena diberi `@Primary`).
- **Notification type yang terpakai:** EMAIL.

### Eksperimen 3: Tanpa @Service
- **Apakah berhasil start?** Tidak.
- **Error message:** Kira-kira: `NoSuchBeanDefinitionException` — tidak ditemukan Bean untuk `GreetingService`, sehingga tidak bisa di-inject ke `HelloController`.
- **Kesimpulan:** Tanpa annotation `@Service`, Spring **tidak mengenali** class tersebut sebagai Bean, sehingga tidak bisa di-inject ke class lain.

### Pertanyaan Refleksi Latihan 1

1. **Apa yang dilakukan `@SpringBootApplication` saat aplikasi dijalankan?**  
   `@SpringBootApplication` merupakan gabungan dari `@Configuration`, `@EnableAutoConfiguration`, dan `@ComponentScan`. Saat aplikasi dijalankan, annotation ini membuat Spring: (1) memindai package dan sub-package dari class yang di-annotate untuk mencari komponen (Controller, Service, dll), (2) mengaktifkan auto-configuration Spring Boot (embedded server, default config, dll), dan (3) mendaftarkan class tersebut sebagai sumber definisi Bean. Hasilnya, Spring membuat ApplicationContext, mendeteksi semua Bean, dan melakukan Dependency Injection secara otomatis.

2. **Kenapa kita pakai interface `NotificationService` alih-alih langsung pakai `EmailNotificationService`?**  
   Agar kode yang memakai notifikasi (misalnya OrderService, UserService) bergantung pada kontrak (interface), bukan pada implementasi konkret. Dengan begitu kita bisa mengganti implementasi (Email, SMS, Push) tanpa mengubah class pemakai, memudahkan testing dengan mock, dan mendukung prinsip Dependency Inversion (program to interface, not implementation).

3. **Jika kamu punya 100 class Service, apakah kamu perlu wiring manual di `main()` seperti di Week 0? Kenapa?**  
   Tidak perlu. Spring dengan DI otomatis akan: (1) memindai semua class yang di-annotate (@Service, @Component, @Controller, dll), (2) membuat satu instance (Bean) per tipe yang dibutuhkan, dan (3) meng-inject dependency lewat constructor (atau setter/field) tanpa kita menulis kode wiring di `main()`. Jadi cukup tambahkan annotation dan dependency di constructor; Spring yang mengurus pembuatan dan penyambungan objek.

4. **Apa yang terjadi jika kamu menaruh sebuah `@Service` class di package `com.other.package` yang berbeda dari main class?**  
   Secara default, `@ComponentScan` hanya memindai package dari class yang di-annotate `@SpringBootApplication` dan sub-package-nya. Class di `com.other.package` tidak akan ter-scan, sehingga tidak terdaftar sebagai Bean. Akibatnya: saat ada class yang membutuhkan Service tersebut lewat DI, Spring akan gagal dengan `NoSuchBeanDefinitionException`. Solusinya: pindahkan Service ke dalam package yang di-scan, atau tambahkan `@ComponentScan("com.other.package")` (atau scan base package yang mencakup keduanya).

---

## Latihan 2

### Eksperimen 1: Tabel Perbandingan Profile
| Konfigurasi      | Default        | Dev                 | Prod                |
|------------------|----------------|---------------------|---------------------|
| Port             | 8080           | 8081                | 80                  |
| Greeting prefix  | Selamat datang | Hai (DEV MODE)      | Selamat datang      |
| Dark mode        | false          | true                | false               |
| Admin email      | admin@example.com | dev-admin@localhost | admin@company.com   |
| Log level (root) | INFO           | INFO                | WARN                |
| Log level (app)  | DEBUG          | DEBUG               | INFO                |

### Eksperimen 2: Default Value @Value
- **Hapus `app.notification.max-retry` lalu jalankan tanpa default:** Aplikasi akan error karena property tidak ditemukan (misalnya `Could not resolve placeholder 'app.notification.max-retry'`).
- **Setelah tambah default `@Value("${app.notification.max-retry:5}")`:** Aplikasi jalan normal, nilai `maxRetry` menjadi **5**.
- **Kesimpulan:** Jika property tidak ada dan tidak ada default value, Spring akan **gagal startup (error)**. Solusinya adalah **memberikan default value** dengan sintaks `:nilaiDefault` di dalam `@Value`.

### Eksperimen 3: Logging Level
- **Di DEV (DEBUG level):** `log.debug()` **Ya** tercetak (selain INFO, WARN, ERROR).
- **Di PROD (INFO level):** `log.debug()` **Tidak** tercetak.
- **Kesimpulan:** Log level mengontrol **tingkat detail log yang ditampilkan**. Di production kita set level lebih tinggi (misalnya WARN/INFO) agar **log tidak terlalu ramai, performa lebih ringan, dan informasi sensitif/debug tidak terbuka**.

### Eksperimen 4: StoreInfoService + endpoint /store
- Kode `StoreInfoService` dan endpoint `GET /store` ada di project: `StoreInfoService.java` (service) dan method `showStore()` di `ConfigController.java` (endpoint `/store`).

### Pertanyaan Refleksi Latihan 2

1. **Apa keuntungan menyimpan konfigurasi di `application.properties` dibanding hardcode di Java?**  
   Konfigurasi bisa diubah tanpa compile ulang (misalnya ganti port, URL DB, feature flag), berbeda per environment (dev/prod) lewat file atau profile, dan nilai sensitif bisa dipisah (bahkan diganti dengan env variable). Kode tetap bersih dan mudah dirawat.

2. **Kenapa profile berguna di dunia kerja nyata? Berikan contoh skenario.**  
   Profile memisahkan konfigurasi per environment. Contoh: development pakai database lokal dan log DEBUG, staging pakai DB staging dan log INFO, production pakai DB production, log WARN/ERROR, dan fitur eksperimen dimatikan. Satu codebase, jalan di banyak environment dengan cukup mengaktifkan profile (misalnya `--spring.profiles.active=prod`).

3. **Apa bedanya `logging.level.root=INFO` dan `logging.level.com.example=DEBUG`?**  
   `logging.level.root=INFO` mengatur level default untuk **semua** logger: hanya INFO, WARN, ERROR yang dicetak. `logging.level.com.example=DEBUG` mengatur khusus untuk package `com.example` (dan sub-package): di package itu log DEBUG juga dicetak. Jadi root secara global INFO, sementara untuk `com.example` lebih detail (DEBUG).

4. **Mengapa di production kita tidak pakai log level DEBUG?**  
   Karena DEBUG menghasilkan sangat banyak log (setiap langkah detail), sehingga: (1) performa turun (I/O dan format string), (2) volume log besar dan biaya penyimpanan/analisis naik, (3) risiko kebocoran informasi internal. Production biasanya cukup INFO/WARN/ERROR untuk operasi dan troubleshooting.

5. **Jika ada property yang sama di `application.properties` dan `application-dev.properties`, yang mana yang menang saat profile dev aktif?**  
   Yang menang adalah nilai di **`application-dev.properties`**. Spring Boot memuat dulu `application.properties`, lalu file profile (misalnya `application-dev.properties`) di-load dan **override** property yang sama. Jadi untuk profile dev, konfigurasi spesifik dev akan menimpa nilai default.
