# Struktur Direktori

- [Direktori Akar](#direktori-akar)
  - [Direktori `public`](#direktori-public)
  - [Directori `src`](#direktori-src)
- [Direktori `src`](#direktori-src)
  - [Direktori `@types`](#direktori-@types)
  - [Direktori `app`](#direktori-app)
  - [Direktori `assets`](#direktori-assets)
  - [Direktori `components`](#direktori-components)
  - [Direktori `enums`](#direktori-enum)
  - [Direktori `functions`](#direktori-functions)
  - [Direktori `models`](#direktori-models)

## Direktori Akar

### Direktori `public`

Direktori tempat menyimpan _file-file_ yang dapat diakses secara publik.

### Direktori `src`

Direktori tempat menyimpan _file-file_ inti aplikasi.

## Direktori `src`

### Direktori `@types`

Direktori tempat menyimpan tipe-tipe global.

### Direktori `app`

> [!NOTE]
>
> Sensasi POS mengimplementasikan model perutean App Router. Silahkan mengunjungi [Dokumentasi Next.js](https://nextjs.org/docs/app/building-your-application/routing) untuk mempelajari lebih lanjut.

Direktori tempat menyimpan halaman-halaman untuk rute aplikasi yang sesuai dengan model perutean Next.js yang bernama [App Router](https://nextjs.org/docs/app/building-your-application/routing).

### Direktori `assets`

Direktori tempat menyimpan aset-aset seperti gambar, catatan, atau _file_ lain yang tidak dapat diakses secara publik.

### Direktori `components`

Direktori tempat menyimpan komponen-komponen global yang dapat diakses oleh komponen lain.

### Direktori `enums`

Direktori tempat menyimpan _file-file_ [Enum](https://www.w3schools.com/typescript/typescript_enums.php) yang digunakan oleh aplikasi seperti _file_ `page-url.ts` yang berisi semua rute halaman aplikasi dan _file_ `permission.ts` yang berisi semua aksi yang dapat dilakukan oleh pengguna di dalam aplikasi.

### Direktori `functions`

Direktori tempat menyimpan fungsi-fungsi global yang dapat digunakan oleh komponen lain.

### Direktori `models`

Direktori tempat menyimpan _file-file_ yang dibutuhkan untuk berinteraksi dengan basis data menggunakan pustaka [Dexie.org](https://dexie.org/)