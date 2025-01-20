# Field STA

## Repeated fields

There are 17 records in BLL01 which contain 2 STA fields. Of these, 15 records can be corrected by deleting one of the STA fields (see the table below), and 2 require slightly more complicated amendments. 

#### 015628804
STA fields ```=STA  ## $bDatabase``` and ```=STA  ## $aSUPPRESSED$bunable to determine reason for suppression```<br/>
Delete both STA fields and add ```=STA  ## $aSUPPRESSED$bDatabase```

#### 020986882
STA fields ```=STA  ## $aSUPPRESSED$bDuplicate of Aleph #020977604``` and  ```=STA  ## $aSUPPRESSED$bDuplicate of Aleph # 020977606```<br/>
This _is_ a duplicate of 020977606, but _not_ of 020977604.

020986882 is a better record than 020977606, so 020977606 should be deleted and 020986882 should be un-suppressed.

#### Other records with 2 STA fields

| Record ID | STA field to keep | STA field to delete |
| --------- | ----------------- | ------------------- |
| 005470436 | ```=STA  ## $aSUPPRESSED$bISSN``` | ```=STA  ## $aSUPPRESSED$bNegative Record``` |
| 005568429 | ```=STA  ## $aSUPPRESSED$bISSN``` | ```=STA  ## $aSUPPRESSED$bunable to determine reason for suppression``` |
| 005570421 | ```=STA  ## $aSUPPRESSED$bISSN``` | ```=STA  ## $aSUPPRESSED$bunable to determine reason for suppression``` |
| 005571147 | ```=STA  ## $aSUPPRESSED$bISSN``` | ```=STA  ## $aSUPPRESSED$bunable to determine reason for suppression``` |
| 006861533 | ```=STA  ## $aSUPPRESSED$bPreliminary Record``` | ```=STA  ## $aSuppressed$bunable to determine reason for suppression``` |
| 006879333 | ```=STA  ## $aSUPPRESSED$bPreliminary Record``` | ```=STA  ## $aSuppressed$bunable to determine reason for suppression``` |
| 016194181 | ```=STA  ## $aSUPPRESSED$bPreliminary Record``` | ```=STA  ## $aSUPPRESSED$bunable to determine reason for suppression``` |
| 007198354 | ```=STA  ## $aSUPPRESSED$bDatabase``` | ```=STA  ## $aSUPPRESSED$bunable to determine reason for suppression``` |
| 009918089 | ```=STA  ## $aSUPPRESSED$bDatabase``` | ```=STA  ## $aSUPPRESSED$bunable to determine reason for suppression``` |
| 012445868 | ```=STA  ## $aSUPPRESSED$bDatabase``` | ```=STA  ## $aSUPPRESSED$bunable to determine reason for suppression``` |
| 013138137 | ```=STA  ## $aSUPPRESSED$bDatabase``` | ```=STA  ## $aSUPPRESSED$bunable to determine reason for suppression``` |
| 012909299 | ```=STA  ## $aSUPPRESSED$bISSN``` | ```=STA  ## $aSUPPRESSED$bISSN``` |
| 012913182 | ```=STA  ## $aSUPPRESSED$bISSN``` | ```=STA  ## $aSUPPRESSED$bISSN``` |
| 020414900 | ```=STA  ## $aSUPPRESSED$bRebatched as Serial``` | ```=STA  ## $aSUPPRESSED$bRebatched as Serial``` |
| 016888699 | ```=STA  ## $aSUPPRESSED$bIngested as issues``` | ```=STA  ## $aSUPPRESSED$bNegative Record``` |

## Invalid fields

There are 379 distinct values in STA fields within BLL01. Of these, X values should be amended.

