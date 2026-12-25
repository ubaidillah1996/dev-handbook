## MASALAH : 

diberi dua nombor (list 3 number) linked list, dalam keadaan terbalik, susunan pun terbalik, tambahkan dua nombor itu, dan jawapan dalam bentuk terbalik. penggunaan bahasa adalah javascript.

Input: l1 = [2,4,3], l2 = [5,6,4]
Output: [7,0,8]
Explanation: 342 + 465 = 807

## JAWAPAN :

function addTwoNumbers(l1,l2){
    const dummy = new ListNode(0);
    let current = dummy;
    let carry = 0;

    while(l1 !==null | l2 !== null | carry !== null){
        const x = l1 !==  null ? l1.val : 0;
        const y = l2 !== null ? l2.val :0;

        const sum x + y + carry ;
        carry = Math.floor(sum /10); // 0 atau 1
        current.next = new ListNode(sum % 10); // digit (0-9)

        current = current.next;

        if (l1 !== null) l1 = l1.next; // move to next, tapi cek dulu
        if (l2 !== null) l2 = l2.next; // move to next, tapi cek dulu
    }

    return dummy.next;
}

## PENERANGAN :

1. cara kiraan head dan tail terbalik, sbb soalan dah inform kedudukan reverse, cara kiraan pun reverse. head pergi ke tail, tail pergi ke head, jawapan pun reverse.

2. guna const = jumlah tetap, let = jumlah yang akan berubah, carry = lebihan (0-9> __) dibawah ke digit seterusnya.

3. .next untuk assign new value = new output

CARA IA BERFUNGSI :

1. Dummy Node

kita guna node paslu sebagai 'acnhor'. elak kita perlu handle kes khas untuk node pertama. akhir nanti return balik dummy.next

2. Loop dengan 3 syarat

Loop akan berterusan selagi mana salah satu adalah benar.

## penting : Syarat carry !==0 kritikal. tanpa ni, kesa [9 , 9] + [1] akan bagi hasil salah sebb carry terakhir (1) hilang.

## Trace Contoh 1 :

l1 = [2,4,3], l2 = [5,6,4]

Iterasi	x	y	carry (masuk)	sum	digit	carry (keluar)	Hasil
1	2	5	0	7	7	0	[7]
2	4	6	0	10	0	1	[7,0]
3	3	4	1	8	8	0	[7,0,8]
Loop tamat (kedua-dua list habis, carry=0) → return [7,0,8] 

## Trace Contoh 3 (Kes Carry Berpanjangan) :

l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]

Iterasi	x	y	carry	sum	digit	carry baru
1	9	9	0	18	8	1
2	9	9	1	19	9	1
3	9	9	1	19	9	1
4	9	9	1	19	9	1
5	9	0	1	10	0	1
6	9	0	1	10	0	1
7	9	0	1	10	0	1
8	0	0	1	1	1	0
Hasil: [8,9,9,9,0,0,0,1]  — perhatikan iterasi ke-8 berlaku hanya sebab carry masih 1.

## Kompleksiti :

Masa : O(max(m,n)) - satu lalun, m & n = panjang list
Ruang : O(max(m, n)) — untuk senarai hasil (dummy node = O(1) tambahan)

## Perkara Penting untuk Diingat :

1. Jangan tukar list kepada integer — nombor boleh jadi sangat besar (100 digit), akan overflow dan lambat. Simulasi tambah digit-by-digit adalah cara betul.

2. Jangan lupa carry !== 0 dalam syarat loop — ini kesilapan paling biasa.

3. Guna dummy node — corak biasa untuk masalah linked list yang perlu "bina" senarai baru. Ia elak if (head === null) khas.

4. sum % 10 dan Math.floor(sum / 10) — formula asas untuk dapat digit dan carry.

5. Urutan terbalik adalah kelebihan — kita tak perlu reverse list dulu; kita terus tambah dari head. 

