Daftar Service kepegawaian :
### asn/biodata/seorangasn?nip=1234567
Service digunakan untuk memperoleh biodata seorang ASN.
```
{
    "connection": 1,
    "message": "Data ASN dengan NIP (196805312000032001) ditemukan.",
    "payload": {
        "pegawai_id": "123",
        "skpd_id": "123",
        "nip_baru": "123",
        "nip_lama": "null",
        "nuptk": "null",
        "gelar_depan": "null",
        "gelar_belakang": "null",
        "tempat_lahir": "null",
        "nik": "null",
        "jk": "null",
        "agama_id": "null",
        "status_kawin_id": "1",
        "alamat": "null",
        "domisili_id": "0",
        "alamat_domisili": "null",
        "kode_pos": "null",
        "kode_pos_domisili": "null",
        "no_hp": "null",
        "email": "null",
        "aktif": "Y",
        "tgl_input": "2018-01-19"
    }
}
```
### asn/biodata/seluruhasn
Service digunakan untuk memperoleh seluruh biodata ASN. Bisa difilter dengan menambahkan parameter offset dan limit. Contoh :
```
asn/biodata/seluruhasn?offset=10&limit=5
```
kode tersebut memiliki makna, dapatkan jumlah record sebanyak 5 buah dimulai dari baris ke 10. Nilai kembalian dari service ini dalam bentuk JSON seperti berikut ini :
```
{
    "connection": 1,
    "message": "melakukan query terhadap seluruh biodata ASN",
    "payload": [
        {
            "pegawai_id": "123",
            "skpd_id": "123",
            "nip_lama": "null",
            "nuptk": "null",
            "nama": "abc",
            "gelar_depan": "null",
            "gelar_belakang": "null",
            "tempat_lahir": "null",
            "nik": "null",
            "jk": "null",
            "agama_id": "null",
            "status_kawin_id": "1",
            "alamat": "null",
            "domisili_id": "0",
            "alamat_domisili": "null",
            "kode_pos": "null",
            "kode_pos_domisili": "null",
            "no_hp": "null",
            "email": "null",
            "aktif": "Y"
        },
        ..............
  }
}
```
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