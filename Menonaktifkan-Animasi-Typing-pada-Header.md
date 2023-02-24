Sejak versi 3.7, tema silir menyajikan animasi pada header berupa tulisan yang seolah-olah terketik otomatis (_typed strings_).

Apabila Anda tidak menginginkan animasi tersebut Anda dapat menonaktifkannya dengan cara sebagai berikut:
1. Buka folder `desa/themes/silir` (sesuaikan dengan nama folder tempat menyimpan tema silir)
2. Buka file `layouts/beranda.tpl.php`, hapus kata `typed` pada baris 31 berikut
```php
<h1 class="brand-title text-lg lg:text-xl text-white typed">Sistem Informasi <?= NAMA_DESA ?></h1>
```
menjadi
```php
<h1 class="brand-title text-lg lg:text-xl text-white">Sistem Informasi <?= NAMA_DESA ?></h1>
```
3. Lakukan hal yang sama dengan membuka file `commons/header.php`. Hapus kata `typed pada baris 49
```php
<span class="brand-title typed">Sistem Informasi <?= NAMA_DESA ?></span>
```
menjadi
```
<span class="brand-title">Sistem Informasi <?= NAMA_DESA ?></span>
```
4. Simpan semua perubahan yang telah dilakukan.