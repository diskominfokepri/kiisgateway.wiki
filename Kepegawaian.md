Daftar Service kepegawaian :
### asn/biodata/seorangasn?nip=1234567
Service digunakan untuk memperoleh biodata seorang ASN
### asn/biodata/seluruhasn
Service digunakan untuk memperoleh seluruh biodata ASN. Bisa difilter dengan menambahkan parameter offset dan limit. Contoh :
```
asn/biodata/seluruhasn?offset=10&limit=5
```
kode tersebut memiliki makna, dapatkan jumlah record sebanyak 5 buah dimulai dari baris ke 10
### asn/jumlah
Service digunakan untuk mengetahui total ASN. 

Nilai kembalian dari service ini dalam bentuk JSON seperti berikut ini :
```
{
    "connection": 1,
    "message": "jumlah asn",
    "payload": {
        "jumlah": "22"
    }
}
```