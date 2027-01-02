## PRINTING
system.out.printIn("Hello world!");
// will print Hello world

## PROGRAM BOILERPLATE

kena ada boilerplate untuk run function

contoh :

public class Example{
    public static void main(String[] args {
        system.out.println("text will be printed");
    })
}

execute line start dekat "public static..."
in reality, kena ada boilerplate.

println = print line

## MULTIPLE LINE

public class OhJelma {
    public static void main(String[] args) {
        Sytem.out.print("Hello");
        Sytem.out.println("World");
    }
}

// first print, hanya tulis print
// second baru pakai println

## SHORTCUT for system.out.println = sout

## SEMICOLON separates commands

priblic class Ehjolma {
    public static void main (String[]args) {
        system.out.println("Hello"); Sytem.out.println("World");
    }
}

## READING INPUT

untuk baca input, atau form yang diisi oleh user, ada beberapa benda kena buat.

1. import java.util.scanner; 
2. import tu letak first atas sekali
3. tools tu digunakan untuk read input
4. mesti string

contoh

import java.util.scanner;
// firs import


public class Porgam {
    public static void(String[]args){
        Scanner scanner = new Scanner(System.in);
        // kedua masukkan dulu tools ni

        Sytem.out.println("Tulis kat sini");
        // ketiga, ruang user tulis input

        String message = scanner.nextLine();
        // keempat,tujuan, baca input, assign, dan simpan info
        // scanner.nextLine = tunggu user masukkan input untuk baca

        system.out.println(message);
        // kelima: keluarkan output user di skrin user.
    }
}

5. string boleh guna untuk assign vairable, auto created coontainer pada variable tu

String message = "Hello";
Sytem.out.println(message);
// variable tak perlu quotation mark, nnty output jadi lain.

6. Concatenation - joining strings together.

= variable + output biasa + join pakai concate "+"

## READING STRINGS

kita tahu nak declare variable, nak letak string dalam variable automatic die jadi container.
concate untuk gabung string.
String message = scanner.nextLine boleh guna apa yang dah assign berulang kali.
// sbb die arahan untuk read user input dan return semula string.

// masuk , read, display.

contoh :

import java util.scanner;

public class Program {
    public static void main(String[] args){
        Scanner scanner = new Scanner(system.in); // reading tools

        System.out.println("Ur input is here");
        
        String message = scanner.nextLine();
        // read user input, save to memory, then display bila dipanggil

        //print user input twice
        Sytem.out.println(message);
        Sytem.out.println(message);
        // vairbale yg dha didiclare akan didisplay
    }
}

## INPUT STRING AS A PART OF OUTPUT
// maksudnye, user input, boleh guna untuk display pada output dengan arahan tamabahan, contoh "user input" + concate

## PROGRAM EXECUTION WAITS FOR INPUT
// maksudnya, output yang kita nak display dari user input, boleh plan mana nak keluar dulu, mana akan ikut turutran untuk keluar.

"reader.nextLine()"
"string first = scanner.nextLine()"

// dua command berbeza. reader untuk input berbeza mcm nama first, nama akhir.

## VARIABLES

variable dijadikan sebagai container untuk simpan string, int, double (float number) , boolen. guna simbol "=" sebagai assign.

contoh :
boolean trueOrFalse = true:

system.out.println("Boolean: " + trueOrFalse);

variable adalah unik, takleh sama = error

variable pertama diabaikan jika telah diassign ke var yang baru.

## VARIABLE'S TYPE PERSISTS

variable 'type' tak boleh diubah selepas assign, mcm dari boolean ke int. hanya boleh adalah value sahaja.

## NAMING VARIABLE

gunakan nama yang senang faham dan tak keliru.

pakai format camelcase.
depan rendah, belakang dan seterusnya naik.
untaMinumAir

tak boleh start variable dengan number.

## READING INTEGER

"Integer.valueOf" arahan untuk convert string kepada integer. "42" kepada 42. vaue converted to parameter.

## READING BOOLEAN

"valueOf" kegunaan untuk convert string to boolean. 'Boolean.valueOF'.

## CALCULATING WITH NUMBERS

simbol kalkulator sama as js dan lain2 lang.

# PRECEDENCE DAN PARENTHESES

kalau letak kurungan vs tak letak, boleh efek pengiraan keutamaan nombor yang hendak dikira.

calculate rule : kalau var dah didiclare dan dikira, new assign variable diabaikan.

jika variable tu berbentuk expression (perlu dapatkan jumlah kiraan dahulu), sistem akan calculate untuk dapatkan hasil, baru assign jumlah tu ke variable. // ibarat formula build in.

contoh soalan :
int age = 32;
int height = 178;
height = age + 10;

System.out.println(age);

output : 32. // assigned variable 

DIVISION.

kalau satu float = dua dua float.
kalau salah satu float = dua dua float.

turn into float dengan kaedah "double".

contoh soalan :

int dividend = 3;
int divisor = 2;

double result = dividend / divisor * 1.0;
System.out.println(result);

= 1.0

## CONDITIONAL STATEMENT AND OPERATION

if 
else
if else
if else if, else if, else

comparison terhenti bila salah satu tu true.

CODE INDETATION AND BLOCK STATEMENT.
spacebar

COMPARISON OPERATORS.
sama mcm js.

LOGICAL OPERATORS.
sama mcm js.











