# 🃏 UNO Digital Arena

Game UNO berbasis browser dalam **satu file HTML**. Main sendirian melawan Bot AI, atau online bersama teman lengkap dengan **voice chat** dan **live chat**. Ada dua mode: **UNO Classic** dan **UNO Mercy** yang brutal.

<p align="center">
  <img src="docs/pilih-mode.png" alt="Pilih mode permainan: UNO Classic dan UNO Mercy" width="360" />
</p>

---

## ✨ Fitur

- **Dua mode permainan**: UNO Classic dan UNO Mercy (pilih lewat popup sebelum mulai).
- **Offline vs Bot AI**: tiga tingkat kesulitan (Easy, Normal, Hard), tanpa internet.
- **Online multiplayer**: buat room, bagikan kode 6 karakter, maksimal **6 pemain** per room. Bot AI bisa ditambahkan ke lobby.
- **Main Cepat (Quick Play)**: otomatis masuk ke room yang sedang menunggu dengan mode yang sama.
- **Voice chat (WebRTC)**: mic, atur volume, dan mute pemain tertentu.
- **Live chat**: ada di lobby dan di meja permainan, lengkap dengan Quick Chat (`UNO!`, `Nice!`, `GG`, 😂, 👍).
- **Profil dan statistik**: 10 pilihan avatar, XP dan level, riwayat pertandingan.
- **Win Streak berapi**: 9 tingkat api, dari *Percikan* sampai *Abadi*.
- **Pengaturan permainan sendiri**: jumlah pemain, durasi giliran, jumlah kartu awal, stacking draw, dan lainnya.
- **Responsif**: nyaman di HP maupun desktop.

---

## 🎮 Mode Permainan

| | 🃏 UNO Classic | 💀 UNO Mercy |
|---|---|---|
| **Kartu** | Angka 0–9, Skip, Reverse, +2, Wild, Wild +4 | Semua kartu angka + Skip, Reverse, +2, +4, Skip Everyone, Discard All, Wild Reverse +4, Wild +6, Wild +10, Color Roulette |
| **Stacking Draw** | Nonaktif (default) | Aktif: tumpuk +2/+4/+6/+10 (sama atau lebih besar) |
| **Tak punya kartu cocok** | Tarik 1 kartu (kalau cocok boleh langsung dimainkan) | Tarik terus sampai dapat kartu cocok |
| **Angka 7 dan 0** | Angka biasa, tanpa efek | 7 = tukar tangan dengan pemain pilihan, 0 = semua oper tangan searah putaran |
| **Batas kartu** | Tidak ada | **25+ kartu = langsung kalah** |
| **Menang** | Kartu habis duluan | Kartu habis duluan / satu-satunya yang tersisa |

---

## 🚀 Menjalankan

### Offline (tanpa setup)
Buka `index.html` di browser. Mode **Main vs Bot** langsung jalan tanpa Firebase.

### Online (butuh Firebase)
Mode online, voice chat, dan live chat memakai **Firebase** (Anonymous Auth + Firestore). Selama konfigurasi Firebase kosong, game hanya berjalan offline.

1. Buka [Firebase Console](https://console.firebase.google.com) dan buat project.
2. Tambahkan **Web app**, lalu salin `firebaseConfig`.
3. Aktifkan **Authentication → Sign-in method → Anonymous**.
4. Buat database **Firestore** dan pasang rules di bawah.
5. Di `index.html`, isi `USER_FIREBASE_CONFIG` (sekitar baris 311):

```js
const USER_FIREBASE_CONFIG = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

> `apiKey` Firebase memang aman berada di sisi klien. Keamanan datanya diatur oleh Firestore rules, bukan oleh kerahasiaan key.

#### Contoh Firestore Rules

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Profil dan statistik: hanya milik pemilik akun anonim itu sendiri
    match /artifacts/{appId}/users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    // Room online (termasuk sinyal voice chat di sub-koleksinya)
    match /artifacts/{appId}/public/data/uno_rooms/{roomId} {
      allow read, write: if request.auth != null;
    }
    match /artifacts/{appId}/public/data/uno_rooms/{roomId}/{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

---

## ☁️ Deploy ke Cloudflare Pages

1. Buka **Cloudflare Dashboard → Workers & Pages → Create → Pages → Upload assets**.
2. Upload `index.html` (boleh bersama folder `docs/`). Tidak perlu build command.
3. Setelah jadi, salin domain `*.pages.dev`.
4. Di Firebase: **Authentication → Settings → Authorized domains**, tambahkan domain tersebut.

Cloudflare Pages memakai **HTTPS**, jadi akses mikrofon untuk voice chat bisa berjalan.

---

## 🎙️ Voice Chat dan 💬 Live Chat

- **Mic** menyala otomatis saat match online dimulai (minimal 2 pemain manusia). Browser tetap meminta izin mikrofon, dan mic bisa dimatikan lewat tombol **Mic**.
- Voice memakai **WebRTC**. Sinyalnya dikirim lewat Firestore di sub-koleksi `voice_signals` pada room.
- Di jaringan seluler atau NAT yang ketat, koneksi suara kadang butuh server **TURN**. Isi `VOICE_TURN_SERVERS` di `index.html` dengan TURN milikmu (Cloudflare Realtime TURN, Metered, atau coturn):

```js
const VOICE_TURN_SERVERS = [
  { urls: 'turn:HOST:3478', username: 'USER', credential: 'PASS' }
];
```

- **Live chat** tersedia di lobby dan di meja permainan. Riwayat pesan dibatasi supaya dokumen room tidak membengkak.

---

## 🔒 Data dan Privasi

- **Profil, statistik, dan mode terakhir** disimpan per browser (`localStorage`) dan, saat online, pada ID anonim Firebase milik browser itu. Ganti browser atau hapus data situs berarti mulai dari profil baru.
- **Setiap room terpisah** berdasarkan kode 6 karakter. Hanya yang memasukkan kode itu yang ikut.
- **Main Cepat** bisa mempertemukanmu dengan pemain lain yang sedang mencari lawan. Untuk main khusus dengan teman, gunakan **Buat Room** dan bagikan kodenya.

---

## 🧱 Teknologi

- HTML, CSS, dan JavaScript dalam satu file (`index.html`)
- [Tailwind CSS](https://tailwindcss.com) (CDN) dan [Lucide Icons](https://lucide.dev)
- [Firebase](https://firebase.google.com) Anonymous Auth + Firestore (opsional, untuk online)
- WebRTC untuk voice chat
- Kartu digambar dengan SVG, tanpa file gambar eksternal

---

## 📁 Struktur

```
.
├── index.html        # seluruh game (UI, logika, bot, online, voice, chat)
├── README.md
└── docs/
    └── pilih-mode.png   # tampilan popup pilih mode
```

---

## 🖼️ Menambah Screenshot Lain

Ambil screenshot dari HP atau browser, simpan di `docs/`, lalu tambahkan ke README:

```md
![Meja permainan](docs/meja-permainan.png)
![Profil dan statistik](docs/profil.png)
![Win streak](docs/win-streak.png)
```

---

## 📝 Catatan

Proyek ini dibuat sebagai game UNO penggemar dan tidak berafiliasi dengan Mattel atau merek UNO® resmi.
