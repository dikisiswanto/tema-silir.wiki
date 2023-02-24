Tampilan beranda pada tema silir mempunyai _style_ bawaan tampak seperti gambar berikut:

![image](https://user-images.githubusercontent.com/22239074/221308317-4e823f5a-f984-40fd-b3ef-dfeb694e5575.png)

Selain _style_ di atas, tema silir dapat diubah menjadi tampilan seperti ini:

![image](https://user-images.githubusercontent.com/22239074/221311338-2e050382-55b2-4f84-bb48-314a9a29d527.png)

Adapun cara untuk berpindah dari satu style ke style yang lain dapat dilakukan dengan cara, sebagai berikut:
1. Buka folder `desa/themes/silir` (silakan sesuaikan dengan nama folder tempat penyimpanan tema silir)
2. Buka file `template.php`
3. Edit baris 14
```php
<?php $this->load->view($folder_themes .'/layouts/beranda.tpl.php') ?>
```
menjadi
```php
<?php $this->load->view($folder_themes .'/layouts/beranda2.tpl.php') ?>
```
4. Simpan perubahan yang telah dilakukan

> Konfigurasi di atas berlaku sebaliknya apabila hendak berpindah dari satu jenis tampilan ke tampilan lainnya.