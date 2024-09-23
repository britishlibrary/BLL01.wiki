# BLL01 initial analysis

## Subfields present

The table below lists the subfield codes defined for each field, along with the actual subfield codes found to be present in BLL01.

^ denotes a blank character being used as a subfield code. Spaces within lists of characters are to aid readability.

<details>

<summary>Table of fields (click to expand)</summary>

| Field tag | Obsolete? | Permitted subfields | Subfields present | Illegal subfields |
| --------- | --------- | ------------------- | ----------------- | ----------------- |
| 010 |  | 8 abz | abcdez | cde |
| 011 | obsolete | a | a |  |
| 013 |  | 68 abcdef | a |  |
| 015 |  | 268 aqz | 2 F abcqz | F bc |
| 016 |  | 28 az | 2 az |  |
| 017 |  | 268 abdiz | 2 abz |  |
| 018 |  | 68 a | a |  |
| 019 |  | a | 2 abcdlqy | 2 bcdlqy |
| 020 |  | 68 acqz | ^ 0123456789 ACNQZ abcdehjnpqsvxyz | ^ 01234579 ACNQZ bdehjnpsvxy |
| 022 |  | 01268 almyz | 012 Y abcijlmxyz | Y bcijx |
| 024 |  | 268 acdqz | 12 acdqz | 1 |
| 025 |  | 8 a | a |  |
| 026 |  | 2568 abcde | 2 abce |  |
| 027 |  | 68 aqz | abq | b |
| 028 |  | 68 abq | 026 BE abqvz | 02 BE vz |
| 030 |  | 68 az | az |  |
| 031 |  | 268 abcdegmnopqrstuyz | 2 a |  |
| 032 |  | 68 ab | ab |  |
| 033 |  | 012368 abcp | abcy | y |
| 034 |  | 012368 abcdefghjkmnprstxyz | 23 abcdefghpstz |  |
| 035 |  | 68 az | 69 abcdhqz | 9 bcdhq |
| 036 |  | 68 ab | ab |  |
| 037 |  | 3568 abcfgn | 235 abcdfgnq | 2 dq |
| 038 |  | 68 a | a |  |
| 039 | obsolete | pa | abcdhpyz | bcdhyz |
| 040 |  | 68 abcde | ` 23568 ABCDEFJOU abcdefmqsu | ` 235 FABCDEFJOU fmqsu |
| 041 |  | 23678 abccdefghhijkmnpqrt | 12 abcdefghjklmnpqr | 1 l |
| 042 |  | a | 09 S abcdehu | 09 S bcdehu |
| 043 |  | 01268 abc | 025 abcefhrt | 5 efhrt |
| 044 |  | 268 abc | abcde | de |
| 045 |  | 68 abc | abc |  |
| 046 |  | 2368 abcdejklmnopxz | 2 abcdejklmopsx | s |
| 047 |  | 28 a | 2 ab | b |
| 048 |  | 28 ab | 2 abd | d |
| 050 |  | 01368 abd | 3 abcdiux | ciux |
| 051 |  | 8 abc | abc |  |
| 052 |  | 01268 abcd | 2 abd |  |
| 055 |  | 01268 ab | 2 abz | z |
| 060 |  | 018 ab | abf | f |
| 066 |  | abc | ac |  |
| 070 |  | 018 ab | ab |  |
| 072 |  | 268 ax | 2 ax |  |
| 074 |  | 8 az | az |  |
| 080 |  | 01268 abx | 28 abx |  |
| 082 |  | 012678 abbmq | 28 abcdhijmq | cdhij |
| 083 |  | 012678 acmqyz | 28 aq |  |
| 084 |  | 012678 abq | 0259 L abcdqt | 59 L cdt |
| 085 |  | 0168 abcfrstuvwyz | 8 absz |  |
| 086 |  | 01268 az | 2 az |  |
| 088 |  | 68 az | 8 az |  |
| 090 | obsolete | ab | ab |  |
| 091 | obsolete | a | a |  |
| 100 |  | 0124678 abcdefgjklnpqtu | $(, 0123456789 BCDEJQ abcdefghjklmnopqstuvwx | $(, 359 BCDEJQ hmosvwx |
| 110 |  | 0124678 abcdefgklnptu | 01467 ABEI abcdefgjklnpqstvwx | ABEI jqsvwx |
| 111 |  | 0124678 abcdefgjklnpqtu | 0146 abcdefgjklnpqstx | sx |
| 130 |  | 012678 adfghklmnoprst | 016 abdfghiklmnopqrsty | biqy |
| 210 |  | 2678 ab | 26 abc | c |
| 222 |  | 68 ab | 6 abclnp | clnp |
| 240 |  | 012678 adfghklmnoprs | 0126 S abcdefghiklmnopqrst | S bceiqt |
| 241 | obsolete | ah | amny | mny |
| 242 |  | 68 abcdehnpy | 6 abcnpy |  |
| 243 |  | 68 adfghklmnoprs | abfgklnost | bt |
| 245 |  | 678 abcdefghknps | ^#$-[\ 012345689 ABCDGILMPSTV abcdefghiklmnopqrstuvwz | ^#$-[\ 0123459 ABCDGILMPSTV ilmoqrtuvwz |
| 246 |  | 5678 abdefghinp | ^$'( 123568 ABCDEFGHIJLMNOPQRSTUVWZ abcfghilnoprstvw | ^$'( 123 ABCDEFGHIJLMNOPQRSTUVWZ clorstvw |
| 247 |  | 678 abdefghnpx | 6 abcfghnpx | c |
| 250 |  | 3678 ab | 3568 abcgln | 5 cgln |
| 251 |  | 012368 a | a |  |
| 254 |  | 68 a | 6 a |  |
| 255 |  | 678 abcdefg | 6 abcdefg |  |
| 256 |  | 678 a | 6 a |  |
| 257 |  | 01268 a | 2 a |  |
| 260 |  | 368 abcdefg | $[ 1234689 ABCGILPSX abcdefgjnopqtvz | $[ 1249 ABCGILPSX jnopqtvz |
| 261 | obsolete | 68 abdef | abc | c |
| 262 | obsolete | 68 abckl | ac |  |
| 263 |  | 68 a | 1 abc | 1 bc |
| 264 |  | 3678 abc | [ 1234678 CDFP abcdefgvx | [ 124 CDFP defgvx |
| 265 | obsolete | 6 a | 6 abc | bc |
| 270 |  | 468 abcdefghijklmnpqrz | abcdeghjklmnpq |  |
| 300 |  | 3678 abcefg | ^$:[ 012345678 CEP abcdefgimnpqvx | ^$:[ 01245 CEP dimnpqvx |
| 301 | obsolete | abcdef | a |  |
| 306 |  | 68 a | a |  |
| 307 |  | 68 ab | a |  |
| 310 |  | 01268 ab | 6 abf | f |
| 315 | obsolete | 6 ab | a |  |
| 321 |  | 01268 ab | 6 abcf | cf |
| 334 |  | 01268 ab | 2 a |  |
| 335 |  | 0123678 ab | 2 a |  |
| 336 |  | 0123678 ab | 012368 abcs | cs |
| 337 |  | 012368 ab | 0236 abc | c |
| 338 |  | 012368 ab | 01236 abgrst | grst |
| 340 |  | 012368 abcdefghijklmnopq | 23 abcdegklmnp |  |
| 342 |  | 268 abcdefghijklmnopqrstuvw | 2 abcdefghijkpqrs |  |
| 343 |  | 68 abcdefghi | abcd |  |
| 344 |  | 012368 abcdefghij | 23 abcgh |  |
| 345 |  | 012368 abcd | 23 a |  |
| 346 |  | 012368 ab | 23 ab |  |
| 347 |  | 012368 abcdef | 023 abcdef |  |
| 348 |  | 0123678 abcd | 023 abcd |  |
| 350 | obsolete | 6 ab | a |  |
| 351 |  | 368 abc | a |  |
| 352 |  | 68 abcdefgiq | abc |  |
| 353 |  | 012368 ab | a |  |
| 362 |  | 68 az | 6 C az | C |
| 363 |  | 68 abcdefghijklmuvxz | 8 ai |  |
| 365 |  | 268 abcdefghijkm | 2 abcdj |  |
| 366 |  | 268 abcdefgjkm | 2 abcdfgjkm |  |
| 370 |  | 01234678 cfgistuv | 24 cfgi |  |
| 377 |  | 0123678 al | a |  |
| 380 |  | 0123678 a | 012 a |  |
| 381 |  | 0123678 auv | a |  |
| 382 |  | 0123678 abdenprstv | 123 abdenprstv |  |
| 383 |  | 23678 abcde | 23 abcde |  |
| 384 |  | 013678 a | 3 a |  |
| 385 |  | 0123678 abmn | 2 amn |  |
| 386 |  | 01234678 abimn | 023 aimn |  |
| 388 |  | 0123678 a | 2 a |  |
| 400 | obsolete | 468 abcdefgklnpqtuvx | 6 adqtv |  |
| 410 | obsolete | 468 abcdefgklnptuvx | abtv |  |
| 411 | obsolete | 468 abcdefgklnpqtuvx | ad |  |
| 440 | obsolete | 068 anpvwx | 6 av |  |
| 490 |  | 3678 alvxyz | 013689 EVX abcdefiklnpstvwxyz | 019 EVX bcdefiknpstw |
| 500 |  | 35678 alxz | - 235689 ACOPS abcdegnpqrtuvx | - 29 ACOPS bcdegnpqrtuv |
| 501 |  | 5678 a | 56 a |  |
| 502 |  | 678 abcdgo | 6 abcdgv | v |
| 503 | obsolete | 6 a | 5 a | 5 |
| 504 |  | 68 ab | 6 abcgkrst | cgkrst |
| 505 |  | 678 agrtu | ^$- 012345689 abceglnprtux | ^$- 0123459 bcelnpx |
| 506 |  | 23568 abcdefgqu | 235 abcef |  |
| 507 |  | 68 ab | ab |  |
| 508 |  | 678 a | 6 a |  |
| 509 |  | a | ab | b |
| 510 |  | 3678 abcux | 346 abceuvx | 4 ev |
| 511 |  | 68 a | 6 a |  |
| 513 |  | 68 ab | ab |  |
| 514 |  | 68 abcdefghijkmuz | adeghz |  |
| 515 |  | 678 az | 6 a |  |
| 516 |  | 68 a | a |  |
| 518 |  | 0123678 adop | 3 adop |  |
| 520 |  | 23678 abcuz | ^.\ 1235689 abcgrtu | ^.\ 159 grt |
| 521 |  | 368 ab | 6 abgt | gt |
| 522 |  | 68 a | a |  |
| 524 |  | 2368 a | a |  |
| 525 |  | 68 az | 6 a |  |
| 526 |  | 568 abcdixz | 2 abcdz | 2 |
| 530 |  | 368 abcduz | 36 A abcdgrtu | A grt |
| 532 |  | 368 a | a |  |
| 533 |  | 35678 abcdefmny | 3567 M abcdefghimnv | M ghiv |
| 534 |  | 368 abcefklmnoptxz | 356 abcefklmnoptxz | 5 |
| 535 |  | 368 abcdg | 3 abcg |  |
| 536 |  | 68 abcdefgh | 6 abcdefgh |  |
| 538 |  | 3568 aiu | 356 aciku | ck |
| 539 |  | a | abcdefg | bcdefg |
| 540 |  | 23568 abcdfgqu | 235 abcdefghiu | ehi |
| 541 |  | 3568 abcdefhno | 35 abcdefhnot | t |
| 542 |  | 368 abcdefghijklmnopqrsu | afnpvxy | vxy |
| 543 | obsolete | 6 a | a |  |
| 544 |  | 368 abcden | an |  |
| 545 |  | 68 abu | abu |  |
| 546 |  | 3678 abz | $ 036 T abcgt | $ 0 T cgt |
| 547 |  | 68 az | a |  |
| 550 |  | 678 az | 6 ab | b |
| 552 |  | 68 abcdefghijklmnopuz | ad |  |
| 555 |  | 3678 abcdu | 6 abdu |  |
| 556 |  | 68 az | a |  |
| 561 |  | 3568 abu | 35 L ae | L e |
| 562 |  | 3568 abcde | 35 abcd |  |
| 563 |  | 3568 au | 356 a |  |
| 565 |  | 368 abcde | a |  |
| 580 |  | 568 az | 56 abcpvz | bcpv |
| 581 |  | 368 az | 35 az | 5 |
| 583 |  | 235678 abcdefhijklnouxz | 2358 CN abcdefhijklouxz | CN |
| 584 |  | 3568 ab | 5 a |  |
| 585 |  | 3568 a | 356 ad | d |
| 586 |  | 368 a | 6 a |  |
| 588 |  | 568 a | 56 a |  |
| 590 | obsolete | a | 38 abx | 38 bx |
| 591 |  | a | acdnrt | cdnrt |
| 592 |  | a | a |  |
| 594 |  | ab | ab |  |
| 595 |  | a |  F abf |  F bf |
| 596 |  | a | a |  |
| 597 | obsolete | ab | abcdmz | cdmz |
| 598 |  | a | a |  |
| 599 | obsolete | a | 5 a | 5 |
| 600 |  | 01234678 abcdefghjklmnopqrstuvxyz | $ 012345689 BCDFGJMPX abcdefghjklmnopqrstuvxyz | $ 59 BCDFGJMPX |
| 610 |  | 01234678 abcdefghklmnoprstuvxyz | 01234689 GX abcdefghklnpstuvxyz | 9 GX |
| 611 |  | 01234678 abcdefghjklnpqstuvxyz | 026 abcdeglnpqstvxyz |  |
| 630 |  | 01234678 adefghklmnoprstvxyz | 01269 acdefgklmnopqrstuvxyz | 9 cqu |
| 647 |  | 0123468 acdegvxyz | 02 acd |  |
| 648 |  | 01234678 aevxyz | 026 ayz |  |
| 650 |  | 01234678 abcdegvxyz | $(, 0123456789 BGMPSVZ abcdegklnpstvwxyz | $(, 59 BGMPSVZ klnpstw |
| 651 |  | 01234678 abegvxyz | $ 0124569 X abcdegqtvwxyz | $ 59 X cdqtw |
| 652 | obsolete | axyz | 02 az | 02 |
| 653 |  | 015678 a | 0256 abcdqtvxyz | 2 bcdqtvxyz |
| 654 |  | 0123468 abcevyz | 02 abc |  |
| 655 |  | 01235678 abcvxyz | 01235679 Z abcdelvxyz | 9 Z del |
| 656 |  | 012368 akvxyz | 02 axyz |  |
| 657 |  | 012368 avxyz | 02 adxy | d |
| 658 |  | 01268 abcd | 2 a |  |
| 662 |  | 012468 abcdefgh | 2 abcdfg |  |
| 690 |  | a2 | 2 ay | y |
| 700 |  | 012345678 abcdefghijklmnopqrstux | $( 0123456789 CDHLMOQ abcdefghijklmnopqrstuvwxy | $( 9 CDHLMOQ vwy |
| 710 |  | 012345678 abcdefghiklmnoprstux | $ 01234568 ABC abcdefghiklnopqrstuvwx | $ ABC qvw |
| 711 |  | 012345678 abcdefghijklnpqstux | 01346 abcdefgijklnpstvx | v |
| 715 | obsolete | abefghklmnoprstu | a |  |
| 720 |  | 0145678 ae | 46 abcdeglnqtuvx | bcdglnqtuvx |
| 730 |  | 01234568 adfghiklmnoprstx | 023456 abdefghiklmnoprstvx | bev |
| 740 |  | 568 ahnp | 2568 abcehlnpt | 2 bcelt |
| 751 |  | 01234678 aeg | 024 ae |  |
| 752 |  | 012468 abcdefgh | 246 abcdefg |  |
| 753 |  | 01268 abc | ac |  |
| 755 | obsolete | 2368 axyz | adhitw | dhitw |
| 758 |  | 01234568 ai | 1 tx | tx |
| 760 |  | 4678 abcdghilmnoqstwxy | 6 abcdginqtwx |  |
| 762 |  | 4678 abcdghilmnoqstwxy | acdgtwx |  |
| 765 |  | 4678 abcdghiklmnoqrstuwxyz | 46 abcdghiknstwxz |  |
| 767 |  | 4678 abcdghiklmnoqrstuwxyz | 46 abcdghiknostwxz |  |
| 770 |  | 4678 abcdghiklmnoqrstuwxyz | 6 abcdghikstwxz |  |
| 772 |  | 4678 abcdghiklmnoqrstuwxyz | 67 abcdghikstwxz |  |
| 773 |  | 345678 abdghiklmnopqrstuwxyz | 3467 abcdegiknopqstwxz | ce |
| 774 |  | 45678 abcdghiklmnorstuwxyz | abcdgikorstwxz |  |
| 775 |  | 4678 abcdefghiklmnoqrstuwxyz | 468 I abcdefghikmnoqrstuwxz |  |
| 776 |  | 4678 abcdghiklmnoqrstuwxyz | 4689 X abcdghiklmnoqrstuwxz | 9 X |
| 777 |  | 4678 abcdghiklmnoqrstuwxyz | 678 abcdginstwxz |  |
| 780 |  | 4678 abcdghiklmnoqrstuwxyz | 12467 T abcdghikmnorstuvwxyz | 12 T v |
| 785 |  | 4678 abcdghiklmnoqrstuwxyz | 067 X abcdghiknpstuvwxyz | 0 X pv |
| 786 |  | 4678 abcdghijklmnoprstuvwxyz | 6 abdinstwz |  |
| 787 |  | 45678 abcdghiklmnorstuwxyz | 467 abcdeghiknoqrstwxz | eq |
| 800 |  | 012345678 abcdefghjklmnopqrstuvwxy | 0456 abcdefgklmnopqstvwx |  |
| 810 |  | 012345678 abcdefghklmnoprstuvwxy | 04679 abcdeglnpstuvwx | 9 |
| 811 |  | 012345678 acdefghjklnpqstuvwxy | 6 abcdeklnptv | b |
| 830 |  | 01235678 adfghklmnoprstvwxy | 01356789 X abcdfghklmnpstvwxyz | 9 X bcz |
| 840 | obsolete | ahv | av |  |
| 841 |  | abe | 5 abe | 5 |
| 845 |  | 23568 abcdfgqu | u |  |
| 850 |  | 8 abde | a |  |
| 852 |  | 2368 abcdefghijklmnpqstuxz | 23689 abcdfghijklmnopqstxz | 9 o |
| 853 |  | 2368 abcdefghijklmnoptuvwxyz | 8 abijuvwx |  |
| 854 |  | 2368 abcdefghijklmnoptuvwxyz | u |  |
| 856 |  | 23678 abcdefgghhijkllmnnopqrrsttuvwxyz | . 235679 abcdefhikmnpqstuvwxyz | . 59 |
| 859 |  | ab | abcjx | cjx |
| 863 |  | 68 abcdefghijklmnopqstvwxz | 8 abix |  |
| 866 |  | 268 axz | 0 abcdlnstwxz | 0 bcdlnstw |
| 868 |  | 268 axz | a |  |
| 878 |  | 368 abcdehjlprtxz | 6 a |  |
| 880 |  | 012345678 abcdefghijklmnopqrstuvwxyz | $'(. 0123456789 ABCDL abcdefghijklmnopqrstuvwxyz | $'(. 9 ABCDL |
| 881 |  | 368 abcdefghijklmn | 6 agrtv | rtv |
| 882 |  | 68 aiw | 26 abhpx | 2 bhpx |
| 883 |  | 018 acdquwx | 028 acdqu | 2 |
| 884 |  | agkqu | agkq |  |
| 886 |  | 0123456789 abcdefghijklmnopqrstuvwxyz | 0123467 C abcdefghijklmnopqrstuvwxyz | C |
| 887 |  | 2 a | 2 a |  |
| 909 |  | ab | ab |  |
| 916 |  | a | 26 acs | 26 cs |
| 917 | obsolete | a | a |  |
| 945 |  | a | E abfptvx | E bfptvx |
| 950 |  | asxyz | absxyz | b |
| 954 |  | a | a |  |
| 955 |  | ab | abcdefghinrstw | cdefghinrstw |
| 957 |  | abcdrst | 9 abcdrt | 9 |
| 958 | obsolete | ac | abc | b |
| 959 |  | f | 5 abcefhij | 5 abcehij |
| 960 |  | a | aoqsuwxz | oqsuwxz |
| 961 |  | ab | abfi | fi |
| 962 | obsolete | acf | acf |  |
| 963 | obsolete | abc | abct | t |
| 964 | obsolete | acde | acde |  |
| 966 |  | lu | lu |  |
| 968 |  | abc | abc |  |
| 970 |  | a | a |  |
| 975 | obsolete | ab | ab |  |
| 976 | obsolete | a | a |  |
| 979 |  | 2368 abcdefghijklmnpqstuxz | 234 BJ abcfhjntuxz | 4 BJ |
| 980 | obsolete | a | abcefgiopr | bcefgiopr |
| 985 |  | a | $= 1234568 A abcdefghijklmnqrstuvxyz | $= 1234568 A bcdefghijklmnqrstuvxyz |
| 990 |  | a | a |  |
| 997 |  | a | ac | c |
| A02 | obsolete | az | az |  |
| ACF |  | 3568 abcdefghiu | 135 abcdefghipu | 1 p |
| AQN | obsolete | a | ab | b |
| BGT | obsolete | a | a |  |
| BUF |  | ad | AD ad | AD |
| CAT |  | abclh | 25 abcdehilqtwz | 25 deiqtwz |
| CFI |  | 3568 abcdefghiu | 5 abcefghi |  |
| CNF |  | acden | $( abcdekntv | $( bktv |
| DGM |  | a | ab | b |
| DRT |  | a | a |  |
| EST |  | a | a |  |
| EXP |  | ad | ad |  |
| FFP |  | ab | ab |  |
| FIN |  | ad | 2 ABDHJY abcdefjrsyz | 2 ABDHJY bcefjrsyz |
| LAS |  | abclh | abchl |  |
| LCS | obsolete | 3678 alvxyz | 6 abvx | b |
| LDO |  | abcd | abcd |  |
| LEO |  | a | F a | F |
| LET |  | a | a |  |
| LKR |  | abiklmnprvy | $ BP abdeijklmnprstvwy | $ BP dejstw |
| MIS |  | a | a |  |
| MNI |  | a | a |  |
| MPX | obsolete | a | a |  |
| NEG | obsolete | a | a |  |
| NID |  | a | a |  |
| OBJ |  | a | a |  |
| OHC |  | a | a |  |
| ONS |  | 2 atx | 2 abdtx | bd |
| ONX |  | abc | abc |  |
| PLR |  | ab | ab |  |
| SID |  | abc | abcd | d |
| SRC |  | ab | ` 12 B abcdejt | ` 12 cdejt |
| SSD | obsolete | a | a |  |
| STA |  | ab | abd | d |
| TOC |  | a | a |  |
| UNO |  | a | a |  |

</details>