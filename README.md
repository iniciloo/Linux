Tebak Gambar Seru - Web App

Aplikasi web interaktif sederhana bertema permainan populer "Tebak Gambar". Pemain ditantang untuk menebak frasa atau kata berdasarkan kombinasi gambar (rebus) yang ditampilkan di layar.

🚀 Fitur Utama

Sistem Level: Permainan berlanjut secara otomatis ke level berikutnya setelah jawaban benar.

Sistem Koin (🪙): Pemain mendapatkan 25 koin untuk setiap jawaban yang benar.

Sistem Nyawa (❤️): Pemain memiliki 5 nyawa. Jika salah menebak, nyawa akan berkurang. Permainan berakhir jika nyawa habis.

Fitur Hint (💡): Pemain bisa membeli petunjuk (clue) seharga 50 koin untuk mempermudah tebakan.

Desain Responsif: Menggunakan Tailwind CSS untuk tampilan yang optimal di perangkat mobile maupun desktop.

Animasi Interaktif: Efek visual saat gambar muncul dan transisi modal sukses yang menarik.

🛠️ Teknologi yang Digunakan

HTML5: Struktur utama aplikasi.

Tailwind CSS: Framework CSS untuk styling cepat dan desain responsif.

JavaScript (Vanilla): Logika permainan, manajemen state (skor/nyawa), dan manipulasi DOM.

Google Fonts: Menggunakan font 'Fredoka One' untuk nuansa game dan 'Quicksand' untuk keterbacaan.

Unsplash API: Digunakan sebagai sumber gambar berkualitas tinggi untuk teka-teki.

📖 Cara Menjalankan

Buka file tebak_gambar.html di browser favorit kamu (Chrome, Edge, Firefox, dll).

Perhatikan gambar yang muncul di kotak utama.

Ketik jawaban kamu di kolom input (huruf besar/kecil tidak berpengaruh karena sistem otomatis mengubahnya menjadi kapital).

Klik tombol CEK atau tekan tombol Enter.

⚙️ Cara Menambah Level Baru

Kamu bisa menambah atau mengubah teka-teki dengan mengedit variabel questions pada bagian <script> di dalam file HTML. Formatnya adalah sebagai berikut:

{
    level: 6, // Nomor level selanjutnya
    answer: "JAWABAN DISINI", // Harus menggunakan huruf kapital
    clue: "Petunjuk singkat",
    items: [
        { 
            type: 'image', 
            src: 'URL_GAMBAR_UNSPLASH', 
            alt: 'Deskripsi Gambar' 
        },
        { 
            type: 'text', 
            content: '+' // Gunakan ini jika ingin menambah simbol plus atau teks di sela gambar
        }
    ]
}


📝 Catatan Penting

Aplikasi ini menggunakan gambar langsung dari internet (Unsplash). Pastikan kamu terhubung dengan internet saat memainkannya agar gambar dapat dimuat dengan sempurna.

Dibuat dengan ❤️ menggunakan HTML, CSS, dan JavaScript.
