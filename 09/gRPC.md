[Kembali](README.md)<br>
<b>Praktikum Sistem Terdistribusi Dan Terdesentralisasi Minggu 09</b><br>
Nama: Basilius Rivalno<br>
NIM: 255410027<br>
Dosen: Dr.Bambang Purnomosidi D. P.<br>

<b>gRPC</b>
gRPC (singkatan dari gRPC Remote Procedure Calls) merupakan mekanisme dan
spesifikasi untuk komunikasi antara 2 node / komputer dengan menggunakan protocol
buffers sebagai serialisasi data antara 2 node tersebut.<br>

1. Menginstal dependensi
![install](images/mod09.13.png)

2. Service.proto
![service.proto](images/mod09.14.png)
service.proto adalah file yang berfungsi sebagai kontrak komunikasi antara gRPC Client dan gRPC Server. File ini mendefinisikan struktur data yang dikirim oleh client (Request), struktur data yang dikembalikan oleh server (Response), serta layanan atau prosedur (RPC) yang dapat dipanggil oleh client, seperti GetSdm.

3. Kompilasi service.proto
![compile](images/mod09.15.png)
dua file service_pb2.py berfungsi untuk definisi message Protocol Buffers serta service_pb2_grpc.py berisi kode stub client dan kerangka service gRPC.