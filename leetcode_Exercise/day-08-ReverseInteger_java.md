## SOALAN :

Given a signed 32-bit integer x, return x with its digits reversed. If reversing x causes the value to go outside the signed 32-bit integer range [-231, 231 - 1], then return 0.

Assume the environment does not allow you to store 64-bit integers (signed or unsigned).

 

Example 1:

Input: x = 123
Output: 321
Example 2:

Input: x = -123
Output: -321
Example 3:

Input: x = 120
Output: 21
 

Constraints:

-231 <= x <= 231 - 1

------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## JAWAPAN + PENERANGAN :

1. Makna soalan : Diberi signed 32- bit integer 'x' dengan digit terbalik. kalau hasil terbalik selepas kiraan tu overflow (keluar atau lebih dari range signed 32-bit), back to 0.

Range signed 32-bit integer :

- Minimum : -2, 147, 483, 648 ('Integer.MIN_VALUE')
- Maximum : 2, 147, 483, 647('Integer.MAX_VALUE')

CONTOH : fahamkan apa jadi kalau jawapan diterbalikkan + apa output die

- 123 -> 321 = OK
- -123 -> -321(tanda negatif kekal) = OK
- 120 -> 21 (leading zero hilang, sebab urutan integer, 021 = 21) 
- 1534236469 -> 0 kenapa ? sebab bila diterbalikkan jumlah tu lagi besar dari '2, 147, 483, 647', back to 0 (overflow)

KENAPA SOALAN SEBUT " ASSUME ENVIRONMENT TIDAK BENARKAN DIGIT 64-BIT"?

sebab kalau guna 'long' (64-bit), untuk simpan intermediate result, boleh detect dengan overflow dengan mudah :

long temp = (long) result *10 + digit;
if(temp > Integer.MAX_VALUE || temp < Integer.MIN_VALUE) return 0;
result (int) temp;

2. Macam mana Reverse Integer ni berfungsi?

Extract dari kanan, bina reversed dari kiri.

Setiap ulangan bagi setiap digit :

    1. Ambil digit last - 'digit' = x % 10
    123 / 10 = 12 remainder 3
    12 / 10 = 1 remainder 2
    1 / 10 = 0 remainder 1
    0 / 10 = 0 remainder 0

    result = 321

    2. Buang digit last - x = x /10
    12 = buang 3 - tinggal 121
    1 = buang 2 - tinggal 1
    0 = buang 1 - tinggal 0


    3. Tambah digit ke result - result = result * 10 + digit
    4. Check Overflow - sebelum darab, pastikan result 'result*10 + digit' tak overflow

    Ulang sampai x == 0

3. Jawapan :

class Solution {
    public int reverse(int x) {
        int result =o;

        while (x !=0) {
            int digit = x %10;
            x/=10;

            #check overflow sebelum multiply
            if(result > Integer.MAX_VALUE /10 ||
                (result == Integer.MAX_VALUE / 10 %% digit > 7 )) {
                    return 0;
            }
            if(result < Integer.MIN_VALUE /10 || 
                (result == Integer.MIN_VALUE /10 && digit < -8 )) {
                    return 0;
            }

            result = result * 10 + digit;
        }

        return result;
    }
}

4. Penerangan kod :

# public in reverse (int x)

public = boleh diakses dari luar
int = return type dalam bentuk integer
reverse = nama method
int x = parameter (input integer)

# int result = 0;

variable untuk simpan hasil, dan ia dalam bentuk terbalik, mula dengan 0.
kenapa int? sbb nak hasil akhir dalam bentuk integer.
java wajib int

# while (x != 0){...}

ini untuk loop condition. ulang sampai x jadi 0. maksudnya semua digit dah di extract.
kenapa !=0? sbb x boleh jadi positif, atau jadi negatif. dengan cara ni, loop handle dua dua.

# int digit = x % 10;

step 1, ambil digit terakhir. % adalah modulo bagi remainder.
123 % 10 = 3 (3 adalah digit last)

# x /=10;

step 2, buang digit terkahir: integer division - truncate toward zero
123 /10 = 12 ( digit terakhir adalah 3, dibuang)

# check overflow - sebelum "result * 10 + digit"

kenapa? sebab result * 10 sendiri boleh overflow kalau result dah besar. kalau multiply dulu baru check, dah overflow or corrupted.

# result = result * 10 + digit

bina reversed number. shift 'result' ke kiri (darab 10) - bagi ruang untuk digit baru di bahagian kanan dan dalam bentuk tambah 'digit' itu
contoh : result 32, digit 1 -> 32 * 10 + 1 = 321

# return result;

return hasil, loop tamat bila x == 0. semua digit telah diproses.
kalau overflow berlaku - auto return 0;. method terus exit.


