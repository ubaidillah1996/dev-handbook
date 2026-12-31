## OPTIMISTIC CONCURRENCY - ETAG / IF-MATCH / VERSION COLUMN

Maksud : elak perubahan yang telah dibuat the latest dengan memastikan suatu rekod tidak berubah last ia boleh diakses untuk di baca sebelum menerima sebarang perubahan yang baharu.

kita tidak mengunci database (database row locking) semasa read version, sebaliknya menggunakan kaedah OOC. bergantung pada semakan version (version column) di bahagian database layer dan expose melalui HTTP header ETag serta if-Match.

# BAGAIMANA CARA IA BERFUNGSI?

1. BACA (GET) : client ambil sesuatu dari sumber (resource). server baca baris tersebut termasuk verison column dan bagi response bersama headers ETag.
2. UBAH SUAI : client ubah data secara locally.
3. TULIS (PUT /PATCH): client hantar request semula data yang nak update ke server beserta if-match(sbb tadi dah ETag).
4. SAHKAN / PROCEED (VERIFY & COMMIT) : server buat ubah suai data pada database secara bersyarat supaya nilai pada verison column sama dengan nilai if-Match.
    - sama : updated, nilai version incremented, server response 200ok (berserta ETag baharu)
    - tak sama : takde perubahan, response 412 precondition failed

# GOOD PRACTICE

1. WAJIBKAN IF-MATCH DALAM KOD : untuk elak hacked
2. GUNAKAN STRONG ETAGS: pastikan nilai Etag dibalut dengan tanda "", ikut akta RFC9110, dan elakkan weak Etag untuk pastikan nilai sama untuk semakan.
3. UTAMAKAN INTEGER MENAIK ATAU HASH LEGAP : gunakan interger meningkat secara auto (version) atau cap masa / UUID (updated_at) bagi mengelakkan beban CPU daripada melakukan proses hashing ke atas keseluruhan muatan (payload) JSON semata-mata untuk menjana ETag.

