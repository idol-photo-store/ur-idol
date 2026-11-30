IDOL PHOTO STORE — Petunjuk Singkat
====================================

STRUKTUR BERKAS
  index.html              Seluruh kode situs (HTML + CSS + JS dalam satu file)
  media/photos/           Folder foto idol (dipanggil otomatis oleh index.html)

CARA MENAMBAH FOTO
  Taruh foto di folder media/photos/ dengan nama PERSIS:
    yeonjun.jpg
    soobin.jpg
    hueningkai.jpg
    taehyun.jpg
    beomgyu.jpg
  Buka index.html di browser — foto langsung tampil di kartu.
  Selama file belum ada, kartu memakai placeholder bawaan otomatis.
  Jika foto berformat PNG, ubah CONFIG.photoExt menjadi "png" di bagian atas <script> index.html.

PENGATURAN PEMILIK (bagian paling atas di dalam <script> index.html)
  CONFIG.whatsappNumber   Nomor WhatsApp pemilik (format 62xxxxxxxx, tanpa +)
  CONFIG.pricePerPhoto    Harga per foto (default Rp200)
  CONFIG.packPrice        Harga paket 5 foto (default Rp1.000)
  CONFIG.effortFee        Biaya effort pre-order (default Rp1.000)
  CONFIG.photoDir / CONFIG.photoExt   Folder dan ekstensi foto

CARA PESAN
  Semua tombol checkout membuka WhatsApp dengan pesan yang sudah terisi otomatis.
  Tidak ada pembayaran otomatis di website; konfirmasi dan pembayaran via WhatsApp.
