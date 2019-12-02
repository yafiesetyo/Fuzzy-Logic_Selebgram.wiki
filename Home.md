# MONGGO DISIMAK GAN 

[Pake Bahasa Indonesia, Kalo pake Bahasa Jawa pada ga ngerti ntar hehe]

* **Prolog** : Sebuah perusahaan sambel pecel terkenal di Magetan pingin sambelnya terkenal se Indonesia. Tapi Budhe (pemilik) gatau mau ngendorse sambel pecelnya ke siapa. Sebut saja Bangun, secara sukarela ingin membantu Budhe memilih akun Selebgram yang cocok buat diendorse. Bangun mulai melakukan analisis terhadap 100 akun instagram terbaik (termasuk akun e mbak mia), lalu di cek engagement rate nya juga. Akhirnya dapet lah data itu. Setelah itu, Bangun meminta Bagyo untuk membuat algoritma fuzzy-logic untuk memilih 20 akun terbaik. 

     KOK BACOT DOANG ? SABARRRR, INI BARU MAU NJELASIN HEHE

1. Jadi pertama, kita akan membaca file csv nya dulu. Karena pada baris pertama csv itu hanya keterangan kolom aja ( Si Bangun emang suka nyusahin orang), jadi kita bikin fungsi buat misahin antara keterangan dan nilai nya. Kira-kira seperti ini caranya

   ` b = array_data[1:100]`  

   Maksud nya adalah array_data kita slices untuk ngambil array dari index ke satu sampai ke 99.
2. Sudah ambil datanya kan ? lanjut ke proses **fuzzifikasi**. Apa itu ? intinya kita akan mengabu-abu kan data yang ada. Maksudnya ? Sebenernya fuzzy logic ini bekerja layaknya manusia normal yang suka ngambil keputusan ragu-ragu / abu-abu. Jadi kita akan membuat seluruh data tersebut menjadi 3 klasifikasi: rendah,cukup,tinggi. Nah, dari klasifikasi tersebut dibagi lagi jadi 3 kategori: sudah pasti, bisa jadi, pasti bukan. Buat ilustrasinya, kira-kira kayak gini : 

![](https://jedakis.files.wordpress.com/2012/04/fuzzification2.jpg)

3.  Dari grafik yang telah dibuat, kita implementasikan dalam code, contohnya seperti ini : 

    `if(x>5):nilai = 1`  
    Maksudnya adalah x adalah presentasi dari batas nya, disini aku ngambil contoh fuzzifikasi buat nilai engagement yang pasti bagus. Semuanya kira-kira gitu caranya. Jangan lupa keluarin hasilnya hehe. Penting soalnya buat proses selanjutnya

4. Kemudian, proses **inferensi**. Di proses ini, kita akan mendefinisikan tiap kemungkinan keputusan dari engagement dan jumlah followers. karena tiap kolom (engagement dan jumlah followers) tadi memiliki 3 kemungkinan nilai juga, jadi total kemungkinan adalah 3 pangkat 2 atau 9 kemungkinan hasil.

5. Lalu, dari tiap kemungkinan itu kan terdapat keputusannya, tapi nilai keputusannya berapa ? Dapetnya dari perbandingan nilai atribut kemungkinannya. Misal, `Cukup (jumlah follower) = 0.2 dan Baik (engagement rate) = 0.8` keputusannya misalkan "tolak" ,dari 2 nilai itu kan paling besar adalah 0.8, nah nilai dari "tolak" adalah 0.8. Dan semuanya seperti itu hehe, ini aja dah panjang njelasinnya.

> Misal, `Cukup (jumlah follower) = 0.2 dan Baik (engagement rate) = 0.8` keputusannya misalkan "tolak" ,dari 2 nilai itu kan paling besar adalah 0.8, nah nilai dari "tolak" adalah 0.8.

6. Masih semangat membaca ? hehe. Setelah mendapat nilai keputusannya, dibandingin lagi buat nyari nilai paling gede dari tiap atribut keputusan (tolak, miker-miker sek, dan terima). Sudah ? belum lah, karena kita akan menuju proses terakhir hehe.

7. Selanjutnya adalah proses defuzzifikasi, intinya kebalikan dari proses fuzzifikasi. Bisa disebut proses **pemastian**, **peneguhan** keputusan. tapi dalam bentuk angka hehe. Ada beberapa metode defuzz (singkat aja ya) yang aku tahu, yaitu : 

     * Mamdani  
     * Takagi-Sugeno (bukan Sugiono ya ...)
    
     Nah kalo sekarang kita pake yg sugeno. Kalo pake sugeno gimana emang ? jadi disini kita suruh milih nilai konstan yang bisa dibuat mresentasiin tiap nilai keputusannya, misal nih nilai konstan buat diterima = 100, miker - miker sek = 60, dan tolak = 30. lalu dihitung dengan cara ini : 
> hasil =  Σ hasil_keputusan * batas_keputusan /  Σ hasil_keputusan 

kalo udah keluar hasilnya, selamat anda telah selesai membangun algoritma fuzzy (tanpa library fuzzy atau scikit-fuzzy). Terimakasih telah menyi(meng)mak tulisan ini.


![hehe](https://res.cloudinary.com/dxu5plhcg/image/upload/c_scale,w_400/v1575269290/IMG-20160111-WA0005_ns1kns.jpg)

# HAPPY CODING AND HAPPY NGENDAS !!!

     
  
