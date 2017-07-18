# 1. Persiapan
* Node.js → sebagai serverside
* NPM → Package Manager
* Framework express → web framework
* Socket.IO → websocket (komunikasi realtime pada web)
* Browser → menjalankan aplikasi
## 1.1 Install NodeJS + NPM
* Download Node.js [disini](https://nodejs.org/en/)
* Esktrak file node js lalu pindahkan ke  folder “/usr/local” atau Ketikan perintah:
  * tar -C /usr/local --strip-components 1 -xJf nodejs-versi.tar.xz
* cek versi Node.js dengan perintah:
  * node -v

# 2. Pembuatan Project
## 2.1 Buat Nama Project
* Buat nama folder sebagai nama project yang akan dijalankan di browser atau ketik perintah:
  * mkdir chat-psj
* masuk ke folder project tadi atau ketik perintah:
  * cd chat-psj
## 2.2 Install Package.json
* Buat file package.json atau ketik perintah: 
  * npm init
  * lalu enter sampai selesai (konfiguraasi default)
## 2.3 Install dependency atau module express dan socket.io
* Install module express dan socket.io melalui NPM atau menambahkan lewat file package.json
* buka file package.json
* tambahkan baris berikut sebelum kata “author”
```
"dependencies": {
	  	"express": "*",
	  	"socket.io": "*",
	  },
```
* masuk ke folder project “chat-psj”, lalu buka terminal
* install dependencies dengan perintah:
  * npm install
* maka akan ada folder node_modules yang berisi dependencies atau module yang tadi ditambahkan pada file package.json
## 2.4 Membangun View
* Buat file index.html di dalam folder project “chat-psj” atau ketik perintah:
  * touch index.html
* Membuat kerangka website (html) chatting oleh → yunita
  * source code bisa dilihat [disini](https://github.com/kulitkerang/TA-Pemrograman-Sistem-Dan-Jaringan/blob/master/index.html)
* Membuat style website (css) chatting oleh → chandra
  * source code bisa dilihat [disini](https://github.com/kulitkerang/TA-Pemrograman-Sistem-Dan-Jaringan/blob/master/css/style.css)
## 2.5 Membangun Server
* Buat file index.js di dalam folder project “chat-psj” atau ketik perintah:
  * touch index.server
* Buat kodingan server.js
  * source code bisa lihat [disini](https://github.com/kulitkerang/TA-Pemrograman-Sistem-Dan-Jaringan/blob/master/server.js)

# 3. How To Run Application
* Buka Terminal (ctrl + atl + t)
* Masuk ke folder chat-psj
* Jalankan server.js di terminal dengan perintah
  * node server.js
* Buka browser (chrome/firefox)
* Ketik di url browser: localhost:9000

# 4. Contributing
1. Yunita Surahman as Frontend (HTML)
2. Candra Eka Kusnaidi as Frontend (CSS)
3. Alvino Gartner as Frontend (JavaScript)
4. Aufa Billah as Backend (NodeJS + Express)
5. Taufiqul Hidayah as Backend (Express + Socket.io)

# 5. Credits
1. [Pak Hilmy](https://github.com/hilmiat) sebagai Dosen Mata Kuliah Pemrograman Sistem dan Jaringan
2. [Tuts+](https://code.tutsplus.com/tutorials/real-time-chat-with-nodejs-socketio-and-expressjs--net-31708)
3. [Code Course](https://www.youtube.com/playlist?list=PLfdtiltiRHWHZh8C2G0xNRbcf0uyYzzK_)
4. [Sekolah Koding](https://www.sekolahkoding.com/)