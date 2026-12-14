# SecCollection

Selamat datang di `SecCollection`, kumpulan daftar keamanan siber yang dikumpulkan dari berbagai sumber, sudah disortir, dan dirapikan dalam satu repositori.

## Gambaran umum

Di sini kamu menemukan daftar CMS, ekploitasi, kata sandi, dan wordlist dalam beragam bahasa, semuanya dirangkum dari banyak kumpulan lain. Alasannya sederhana: menggalinya satu per satu dari berbagai situs memakan waktu.

Kumpulan ini ditujukan untuk profesional, peneliti, dan siapa pun yang minat di bidang keamanan siber. Biasanya dipakai untuk pemindaian, pengujian, atau belajar dari daftar yang sudah ada.

Catatan: isi file daftar tidak diterjemahkan. Wordlist, payload, dan path adalah data, bukan teks, sehingga harus tetap utuh. Yang diterjemahkan hanyalah dokumentasinya.

## Koleksi

| Folder | Isi |
| --- | --- |
| `Discovery-and-Fuzzing/` | Daftar untuk penemuan konten dan fuzzing. `Mixed/` berisi daftar tujuan umum (termasuk set `Directories/`), `CMS-and-software/` punya satu folder per produk, `Specific-types/` dikelompokkan menurut teknologi (PHP, ASP, JSP, API, ...), lalu `Specific-extensions/`, `Specific-language/`, `Parameters/`, dan `Other/`. |
| `Exploiting/` | Daftar payload per jenis serangan: `XSS/`, `SQL-injection/`, `Command-injection/`, `Template-injection/`, `LFI/`, `Path-traversal/`, `SSRF/`, `XML-and-XXE/`, `File-upload/`, `Open-redirect/`, `JSONP/`, `Bypass/`, `Stressing/`, dan `Other/`. |
| `Passwords/` | `Common-and-top/`, `Default-Credentials/`, `Services/` (SSH, RDP, basis data, router, ...), `Wifi/`, `Webshells/`, `Corporate/`, `Specific-language/`, `Malware-and-honeypots/`, `Dumps/` (termasuk `Leaked-databases/`) dan `Other/`. |
| `Usernames/` | `Common/`, `Default/`, `Names/`, dan `Statistically-Likely/`. |
| `Subdomains/` | Dikelompokkan menurut ukuran: `Small/` (di bawah 10 ribu baris), `Medium/` (10 ribu sampai 500 ribu), dan `Large/` (di atas 500 ribu), serta `Vhosts/`, `Scraped/` (daftar yang diambil dari log sertifikat dan situs web), dan `Other/`. |
| `Wordlists/` | Kosa kata untuk sekitar 60 bahasa, dari Inggris, Belanda, Prancis, Jerman, dan Rusia hingga Arab, Tiongkok, Jepang, Korea, Yunani, Finlandia, Hindi, Vietnam, dan masih banyak lagi. |
| `Other/` | Sumber daya lain: `Web/` (user-agent, protokol HTTP), `Infrastructure/`, `SQLmap/`, `Security-Question-Answers/`, dan `Miscellaneous/`. |

## Konvensi

- Nama folder dan file tidak memakai spasi, jadi path bisa langsung dipakai di baris perintah tanpa kutip. Satu-satunya pengecualian adalah `Exploiting/File-upload/`, di mana nama file aneh itu sendiri adalah payloadnya.
- Kalau beberapa daftar memakai nama sama, variannya memakai jumlah baris sebagai sufiks, misalnya `common.txt`, `common-949.txt`, dan `common-4613.txt`, atau `xss-22k.txt`.
- Daftar teks memakai line ending Unix.
- `Passwords/Dumps/rockyou.txt` dan `rockyou-2.txt` adalah dua separuh satu daftar, dipisah agar tetap di bawah batas 100 MB per file di GitHub. Gabungkan keduanya kalau butuh daftar lengkap.
- Daftar hanya berisi entri. Komentar dan metadata header (`# ...`) sudah dibersihkan.

## Kontribusi

Kontribusi yang membuat daftar di repositori ini lebih berkualitas dan lebih beragam selalu diterima. Kalau mau menambah atau memperbaiki sesuatu, silakan buka pull request.