# Digital resource analysis

> [!NOTE]  
> "Print" is used here as shorthand for physical resources; audio recordings, etc. are therefore included as 'print' material.

## Overview

<details>

<summary><i>(click to expand)</i></summary>

The aim of this exercise is to identify which records describe material which is _linked to_ (as opposed to stored on site).

### Criteria

A record which describes _linked to_ material should have:
* [856](https://www.loc.gov/marc/bibliographic/bd856.html) field - containing the external link
  * 1st indicator: # or 4
  * 2nd indicator: #, 0 or 8
  * Subfields $u (the URL) and $y (display text for the online catalogue)
* 859 field - digital resource flag
  * Subfield $a should contain either *ORR* or *XLD*
  * Subfield $b should also be present
* DRT field - digital record type
  * Subfield $a should contain one of:
    * DCW
    * ETHOS
    * GOOGLEBOOKS
    * LD-ebooks
    * LD-escores
    * MSD
    * PLAYBILL
    * VDEP
    * WW1

#### E-journals
E-journals appear to be treated differently. The DRT field is not present, and the 856 field lacks subfield $y. Instead, subfield $x usually contains BLDSS.

</details>

## 856 in holdings records

<details>

<summary><i>(click to expand)</i></summary>

There are 581 instances of field 856 in 574 records in BLL60. Records can be downloaded from [Reports/Records for linked-to material/Links in holdings records](https://github.com/britishlibrary/BLL01/tree/main/Reports/Records%20for%20linked-to%20material/Links%20in%20holdings%20records).

The records fall into 7 categories:

| Category | Number of records | Subfields in 856 | General form of 856 | 852 | 596 | Notes | 856 in parent | 859 in parent | 959 in parent | Notes on parent |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ASME e-journals](https://github.com/britishlibrary/BLL01/blob/ca2f88cb9f541b23b3de99696b9e787e5c45edd1/Reports/Records%20for%20linked-to%20material/Links%20in%20holdings%20records/Categories/ASME.mrk) | 33 | $u, $y | ```=856  40$uhttp://<journaltitle>.asmedigitalcollection.asme.org/journal.aspx?journalid=<xxxx>$yASME e-journal``` |  No  | ```=596  \\$aASME e-journal``` | | Equivalent 856 without subfield $y<br/>Also: ```=856  \\$31850-9999$uhttps://www.asme.org/$xBLDSS``` | ```=859  \\$aORR$bejournal``` | Yes; mostly ```=959  \\$fCurrently received``` | |  
| [De Gruyter e-book](https://github.com/britishlibrary/BLL01/blob/ca2f88cb9f541b23b3de99696b9e787e5c45edd1/Reports/Records%20for%20linked-to%20material/Links%20in%20holdings%20records/Categories/De%20Gruyter.mrk) | 46 | $u, $y | ```=856  40$uhttp://dx.doi.org/10.1515/<ISBN>$yDe Gruyter ebook``` | One record has ```=852  \\$aBritish Library$bSTI```, which should presumably be deleted | No | | Equivalent 856 without subfield $y | ```=859  \\$aORR$bpurchased ebook``` | No |
| [East View e-books](https://github.com/britishlibrary/BLL01/blob/ca2f88cb9f541b23b3de99696b9e787e5c45edd1/Reports/Records%20for%20linked-to%20material/Links%20in%20holdings%20records/Categories/East%20View.mrk) | 169 | $u, $y | ```=856  40$uhttp://dlib.eastview.com/browse/book/<xxxxx>$yEast View E-book``` | No | No | | No | ```=859  \\$aORR$bdonated ebook``` | No | |
| [Springer e-books](https://github.com/britishlibrary/BLL01/blob/ca2f88cb9f541b23b3de99696b9e787e5c45edd1/Reports/Records%20for%20linked-to%20material/Links%20in%20holdings%20records/Categories/Springer.mrk) | 295 | $u | ```=856  40$uhttp://www.springer.com/gb/``` | Mostly ```=852  \\$aBritish Library$bDSC``` | 2 records have ```=596  \\$aSpringer eBooks (2005-2015)``` and no 852; the 856s in these records have a different form | | ```=856  \\$31850-9999$uhttp://www.springer.com/gb/$xBLDSS```<br/>Most records have other links without $x as well | ```=859  \\$aXLD$bejournal``` and/or ```=859  \\$aXLD$bejournal``` | Mostly ```=959  \\$fCurrently available``` | 852s in parent record indicate that there are print holdings as well | 
| [Crace maps](https://github.com/britishlibrary/BLL01/blob/ca2f88cb9f541b23b3de99696b9e787e5c45edd1/Reports/Records%20for%20linked-to%20material/Links%20in%20holdings%20records/Categories/Crace.mrk) | 15 instances | $3, $u, $y | ```=856  41$3Copy at Maps Crace Port. <xxxx>$uhttp://www.bl.uk/onlinegallery/onlineex/crace/a/<xxxx>.html$yDigitised map``` | 852 with MAPS shelfmark | No | 856 should be moved to BLL01? | 13 records have the same 856 in the parent; 2 are missing | No | No | |
| [IP Open Access](https://github.com/britishlibrary/BLL01/blob/ca2f88cb9f541b23b3de99696b9e787e5c45edd1/Reports/Records%20for%20linked-to%20material/Links%20in%20holdings%20records/Categories/IP%20Open%20Access.mrk) | 10 instances | $u | No standard form | ```=852  71$aBritish Library$bSTI$cBIPC$hIP Open Access``` | No | | No | No | No |

### [Other](https://github.com/britishlibrary/BLL01/blob/ca2f88cb9f541b23b3de99696b9e787e5c45edd1/Reports/Records%20for%20linked-to%20material/Links%20in%20holdings%20records/Categories/Others.mrk)
 - 6 instances, 3 of which are errors (field tag incorrect)
 - Other 856s are:
   - 018127024: ```=856  40$uhttp://bibpurl.oclc.org/web/82910$uhttp://www.cdmy.org/?page_id=16``` <br/>```=856  40$uhttp://cmy.revues.org```
   - 018127118: ```=856  40$uhttp://www.jadaliyya.com/```
   - 018127194: ```=856  40$uhttp://dlib.nyu.edu/aco```


</details>

## SFX records

<details>

<summary><i>(click to expand)</i></summary>

SFX e-resources enable the BL to provide access to content that the Library does not ingest.

| Number of records | 859 | 959 |
| --- | --- | --- |
| 361 | ```=859  \\$aXLD$bejournal$cSFX``` AND ```=859  \\$aELD$bejournal``` | |

</details>

## Summary of criteria

The table below summarises the features _expected_ to be found in records for materials of different types.

<details>

<summary><b>Table of criteria</b> <i>(click to expand)</i></summary>

| Type of material | 852 | 856 | 859 | DRT | Other notes | 
| ---------------- | --- | --- | --- | --- | ----------- |
| **Physical material** | Yes<br/>Subfield $c should _not_ contain DRT<br/>Subfield $j should _not_ contain "Digital Store" or "ELD.DS" | No | No | No | |
| **Material held in a digital store** ||||||
| Legal deposit e-book (without link) | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j should start "ELD.DS" | No (see below for ELD e-book with link) | `$aELD$bebook` | `$aLD-ebooks` | |
| Legal deposit e-score | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j should start "ELD.DS" | No | `$aELD$bescore` | `$aLD-escores` | |
| Legal deposit e-journal (without link) | Yes<br/>Subfield $c does not seem to be present<br/>Subfield $j should start "ELD Digital Store" | No (see below for ELD e-journal with link) | `$aELD$bejournal` | No | |
| DCW<br/>(material digitised in-house?) | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j should start "Digital Store" | No | `$aXLD$bDCW` | `$aDCW` | |
| Google books<br/>(material digitised by Google) | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j should start "Digital Store" | Yes<br/>Subfield $y should contain Google_Books<br/>Subfield $u should be of the form [http://books.google.com/books?vid=BL:A0021507302](http://books.google.com/books?vid=BL:A0021507302) | `$aXLD$bGOOGLEBOOKS` | `$aGOOGLEBOOKS` | 2nd indicator in 856 field seems to be 1 ('version of resource') when 0 ('resource') would be more appropriate |
| Microsoft digitised books<br/>(material digitised by Microsoft) | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j should start "Digital Store" | No | `$aXLD$bMSD` | `$aMSD` | Some records contain `859 ## $aXLD$bMS Digitised` instead or as well |
| Playbills | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j should start "Digital Store" | No | `$aXLD$bPLAYBILL` | `$aPLAYBILL` | |
| WW1 | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j should start "Digital Store" | No | `$aXLD$bWW1` | `$aWW1` | |
| **Linked-to material** ||||||
| Legal deposit e-book (with link) | Sometimes? | Yes<br/>Subfield $x not normally present | `$aELD$bebook` | `$aLD-ebooks` | |
| Legal deposit e-journal (with link) | Sometimes? | Yes<br/>Subfield $y not normally present<br/>Subfield $x normally contains BLDSS | `$aELD$bejournal` | No | |
| EThOS<br/>(theses) | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j is normally a running number which looks like a print shelfmark, but seems to translate to an index within the EThOS database | Optional | `$aXLD$bEThOS` | `$aETHOS` | No 856 links in EThOS records contain subfield $y |
| VDEP<br/>(voluntarily deposited material) | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j normally looks like a print shelfmark | Yes | No | `$aVDEP` | All VDEP records are currently suppressed.<br/>Would 859 need adding to make content accessible? |
| Datasets | No | Yes | `$aXLD$bdatasets` | No | The 859 field appears to have been wrongly added to several records for print material |
| EU Bookshop | No | Yes<br/>Subfield $y should contain "European Union document" | `$aXLD$bEU Bookshop` | No | |
| Marcive | No | Yes | `$aXLD$bMarcive` | No | |
| Web archive | No | Yes<br/>Subfield $y should contain "UK Web Archive" | `$aXLD$bUK Web Archive` | No | |
| e-journal (not legal deposit) | No | Yes?<br/>Subfield $y not normally present<br/>Subfield $x normally contains BLDSS | `$aXLD$bejournal` or `$aORR$bejournal` | No | |
| Other ORR material<br/>(online, reading-room only) | No | Yes | `$aORR` with various values for subfield $b | No | |
| Other XLD material<br/>(online, accessible anywhere) | No | Yes | `$aXLD` with various values for subfield $b | No | |

</details>

## Values found in field 859

The following values were found in field 859. Erroneous values are marked with a red exclamation mark (❗).

<details>

<summary><b>List of values</b> <i>(click to expand)</i></summary>

* ELD ❗ 
* ELD--ebook
* ELD--ejournal
* ELD--emap
* ELD--escore
* ELDzJapan.--ebook ❗ 
* ORR--Alexander Street Press
* ORR--donated ebook
* ORR--ejournal
* ORR--ejournal+ejournal ❗ 
* ORR--JapanKnowledge
* ORR--Organisation for Economic Co-operation and Development
* ORR--purchased ebook
* ORR--SAE mobilus purchased ejournal database
* ORR--World Health Organization
* XLD ❗ 
* XLD+ORR--ejournal ❗ 
* XLD--Cambridge Digital Library
* XLD--datasets
* XLD--DCW
* XLD--DCW+France in the Americas Project
* XLD--edepositIreland
* XLD--ejouarnal ❗ 
* XLD--ejournal
* XLD--e-journal ❗ 
* XLD--EThOS
* XLD--EU Bookshop
* XLD--georeferencer
* XLD--GOGLEBOOKS ❗ 
* XLD--GOOGLEBOOKS
* XLD--GOOGLEBOOKS+France in the Americas Project
* XLD--Knowledge Unlatched
* XLD--Marcive
* XLD--MS Digitised
* XLD--MSD
* XLD--Non-UK official document
* XLD--PLAYBILL
* XLD--Springer e-journal
* XLD--UK Web Archive
* XLD--WW1

</details>

## Analysis

<details>

<summary><i>(click to expand)</i></summary>

Records in BLL01 were categorised according to:
* Field 852
  * Presence or absence of field
  * Collection and sublibrary present
  * Whether the shelfmark(s) present appears to relate to a physical or digital resource
* 856 fields
  * Presence or absence of field
  * Indicators
  * Presence of subfields $u and $y
  * Presence and content of subfield $x
* 859 fields
  * Presence or absence of field
  * Content of subfields $a and $b
* DRT fields
  * Presence or absence of field
  * Content of subfield $a
* FMT fields
  * Presence or absence of field
  * Content of subfield $a
* STA field
  * Presence or absence of field
  * Content of subfield $a

Shelfmarks containing "Digital Store", "ELD.DS" or "e-media" were recorded as relating to digital resources. All other shelfmarks were assumed to indicate physical resources.

3398 possible combinations of these values were found.
Record categories were then analysed to determine:
* Type of resource (e.g. "XLD Google books" or "Print" )
* Type of attached holding (Print, Digital store, External link or Unspecified; this last label was applied when field 852 was present but lacked subfield $j, making it impossible to distinguish between physical and digital resources)
* Whether or not the records are suppressed
* Whether or not there appear to be errors in the fields and subfields analysed

These four attributes were recorded in the filename.

176 different categories were found. The table below lists the categories, and the number of records in each.

> It is logically possible for a print-like shelfmark and an external link to appear in the same record - for example in the case of an electronic publication distributed on CD-ROM and online.

The full analysis is available to download [as a spreadsheet](https://github.com/britishlibrary/BLL01/blob/main/Reports/Categories%20of%20record/Analysis%20and%20categorisation%20of%20types%20of%20record.xlsx)

Lists of record IDs for each category can be found in [this folder](https://github.com/britishlibrary/BLL01/tree/main/Reports/Categories%20of%20record/Lists%20of%20record%20IDs).

<details>

<summary><b>Table of categories</b> <i>(click to expand)</i></summary>

| Category | Number of records |
| -------- | ----------------- |
| ELD + ORR + XLD ejournal - Digital store + External link (BLDSS + other) - Error | 2 |
| ELD + ORR + XLD ejournal - Digital store + Print + External link (BLDSS + other) - Error | 1 |
| ELD + XLD ebook - Digital store + External link (other) | 1 |
| ELD + XLD ejournal - Digital store + External link (BLDSS + OA-J + other) - Error | 2 |
| ELD + XLD ejournal - Digital store + External link (BLDSS + other) - Error | 72 |
| ELD + XLD ejournal - Digital store + External link (BLDSS) - Error | 2 |
| ELD + XLD ejournal - Digital store + Print + External link (BLDSS + other) - Error | 699 |
| ELD + XLD ejournal - Digital store + Print + External link (BLDSS) | 58 |
| ELD + XLD ejournal - Digital store + Print + External link (BLDSS) - Error | 27 |
| ELD + XLD ejournal - External link (BLDSS) - Error | 1 |
| ELD ebook - Digital store | 49 |
| ELD ebook - Digital store - Error | 675,869 |
| ELD ebook - Digital store - Suppressed | 686 |
| ELD ebook - Digital store - Suppressed - Error | 152 |
| ELD ebook - Digital store + External link | 8,622 |
| ELD ebook - Digital store + External link - Error | 25,139 |
| ELD ebook - Digital store + External link - Suppressed | 59 |
| ELD ebook - Digital store + External link - Suppressed - Error | 1,177 |
| ELD ebook - Digital store + Print | 11 |
| ELD ebook - Digital store + Print + External link (BLDSS) | 2 |
| ELD ebook - Digital store + Print + External link (BLDSS) - Error | 1 |
| ELD ebook - Digital store + Print + External link (other) - Error | 1 |
| ELD ejournal - Digital store | 449 |
| ELD ejournal - Digital store - Error | 1 |
| ELD ejournal - Digital store - Suppressed | 81 |
| ELD ejournal - Digital store - Suppressed - Error | 3 |
| ELD ejournal - Digital store + External link (BLDSS + OA-J + other) - Error | 142 |
| ELD ejournal - Digital store + External link (BLDSS + OA-J) | 328 |
| ELD ejournal - Digital store + External link (BLDSS + OA-J) - Error | 5 |
| ELD ejournal - Digital store + External link (BLDSS + other) - Error | 3,804 |
| ELD ejournal - Digital store + External link (BLDSS + other) - Suppressed | 9 |
| ELD ejournal - Digital store + External link (BLDSS) | 274 |
| ELD ejournal - Digital store + External link (OA-C) | 1 |
| ELD ejournal - Digital store + External link (OA-J + other) - Error | 69 |
| ELD ejournal - Digital store + External link (OA-J) | 118 |
| ELD ejournal - Digital store + External link (OA-J) - Error | 223 |
| ELD ejournal - Digital store + External link (OA-M) | 4 |
| ELD ejournal - Digital store + External link (other) - Error | 14,214 |
| ELD ejournal - Digital store + External link (other) - Suppressed - Error | 87 |
| ELD ejournal - Digital store + Print | 9 |
| ELD ejournal - Digital store + Print + External link (BLDSS + OA-J + other) - Error | 4 |
| ELD ejournal - Digital store + Print + External link (BLDSS + OA-J) | 8 |
| ELD ejournal - Digital store + Print + External link (BLDSS + other) - Error | 4,565 |
| ELD ejournal - Digital store + Print + External link (BLDSS) | 359 |
| ELD ejournal - Digital store + Print + External link (BLDSS) - Error | 2 |
| ELD ejournal - Digital store + Print + External link (OA-J + other) - Error | 2 |
| ELD ejournal - Digital store + Print + External link (other) - Error | 100 |
| ELD ejournal - External link (BLDSS + OA-J) | 1 |
| ELD ejournal - External link (BLDSS + other) - Error | 14 |
| ELD ejournal - External link (BLDSS) | 2 |
| ELD ejournal - External link (OA-J + other) - Error | 1 |
| ELD ejournal - External link (OA-J) | 10 |
| ELD ejournal - External link (other) - Error | 485 |
| ELD ejournal - External link (other) - Suppressed - Error | 64 |
| ELD ejournal - Print | 1 |
| ELD ejournal - Print - Suppressed | 1 |
| ELD ejournal - Print + External link (BLDSS + other) - Error | 2 |
| ELD ejournal - Print + External link (BLDSS) | 5 |
| ELD emap - Digital store - Suppressed | 44 |
| ELD escore - Digital store | 56,517 |
| ELD escore - External link (other) - Error | 2 |
| NO RESOURCE | 2,512,151 |
| NO RESOURCE - Suppressed | 242,244 |
| NO RESOURCE - Suppressed - Error | 4 |
| ORR - External link | 15,940 |
| ORR - External link - Error | 250 |
| ORR - Print + External link | 1 |
| ORR - Unspecified + External link (other) - Error | 1 |
| ORR + XLD ejournal - Print + External link (BLDSS) | 1 |
| Print | 13,508,001 |
| Print - Error | 578,333 |
| Print - Suppressed | 135,947 |
| Print - Suppressed - Error | 7,288 |
| Print + External link (BLDSS + OA-J) | 2 |
| Print + External link (BLDSS + other) - Error | 3,408 |
| Print + External link (BLDSS) | 178,882 |
| Print + External link (BLDSS) - Error | 46,607 |
| Print + External link (BLDSS) - Suppressed | 15 |
| Print + External link (BLDSS) - Suppressed - Error | 24 |
| Print + External link (other) | 18 |
| Print + External link (other) - Error | 521,925 |
| Print + External link (other) - Suppressed - Error | 521 |
| Unspecified - Digital store | 286 |
| Unspecified - Digital store - Error | 4 |
| Unspecified - Digital store - Suppressed - Error | 364 |
| Unspecified - Digital store + External link (BLDSS) - Error | 13 |
| Unspecified - Digital store + External link (other) - Error | 8 |
| Unspecified - Digital store + External link (other) - Suppressed - Error | 785 |
| Unspecified - Digital store + Print | 37 |
| Unspecified - Digital store + Print - Suppressed | 12 |
| Unspecified - Digital store + Print + External link (BLDSS) - Error | 2,849 |
| Unspecified - Digital store + Print + External link (other) - Error | 1 |
| Unspecified - External link (BLDSS + OA-J + other) - Error | 3 |
| Unspecified - External link (BLDSS + OA-J) | 19 |
| Unspecified - External link (BLDSS + OA-J) - Error | 4 |
| Unspecified - External link (BLDSS + other) - Error | 464 |
| Unspecified - External link (BLDSS) | 14,600 |
| Unspecified - External link (BLDSS) - Suppressed | 33 |
| Unspecified - External link (OA-C) | 4 |
| Unspecified - External link (OA-J + other) - Error | 278 |
| Unspecified - External link (OA-J) | 133 |
| Unspecified - External link (OA-J) - Error | 1 |
| Unspecified - External link (OA-J) - Suppressed | 1 |
| Unspecified - External link (OA-M + other) - Error | 1 |
| Unspecified - External link (OA-M) | 56 |
| Unspecified - External link (OA-M) - Error | 1 |
| Unspecified - External link (other) - Error | 16,996 |
| Unspecified - External link (other) - Error - Suppressed | 44,225 |
| Unspecified - Unspecified + External link (other) - Error | 2,707 |
| Unspecified - Unspecified + External link (other) - Suppressed - Error | 109 |
| VDEP - Suppressed  - Error | 1,116 |
| XLD Datasets - External link | 654 |
| XLD Datasets - External link - Error | 63 |
| XLD Datasets - External link - Suppressed | 84 |
| XLD Datasets - External link - Suppressed - Error | 3 |
| XLD datasets - Print + External link - Error | 1 |
| XLD DCW - Digital store | 4,918 |
| XLD DCW - Digital store - Error | 327 |
| XLD DCW - Digital store - Suppressed | 5 |
| XLD DCW - Digital store + Print | 1 |
| XLD DCW + Google books - Digital store + External link | 42 |
| XLD DCW + Google books - Digital store + External link - Error | 11 |
| XLD ebook - External link (other) | 28 |
| XLD ejournal - Digital store + Print + External link (BLDSS) - Error | 1 |
| XLD ejournal - External link (BLDSS + other) - Error | 5 |
| XLD ejournal - External link (BLDSS) | 41 |
| XLD ejournal - External link (BLDSS) - Error | 1 |
| XLD ejournal - Print + External link (BLDSS + other) - Error | 499 |
| XLD ejournal - Print + External link (BLDSS) | 117 |
| XLD ejournal - Print + External link (BLDSS) - Error | 45 |
| XLD ejournal - Print + External link (other) - Error | 4 |
| XLD emap (georeferencer) - External link | 48,072 |
| XLD emap (georeferencer) - External link - Error | 3,113 |
| XLD Ethos - Print | 366,822 |
| XLD Ethos - Print - Error | 5 |
| XLD Ethos - Print - Suppressed | 141 |
| XLD Ethos - Print - Suppressed - Error | 180 |
| XLD Ethos - Print + External link | 269,187 |
| XLD Ethos - Print + External link - Error | 6 |
| XLD Ethos - Print + External link - Suppressed | 311 |
| XLD EU Bookshop - External link | 87,664 |
| XLD EU Bookshop - External link - Error | 9 |
| XLD EU Bookshop - Print + External link | 7 |
| XLD Google books - Digital store + External link | 369,048 |
| XLD Google books - Digital store + External link - Error | 166,095 |
| XLD Google books - Digital store + External link - Suppressed | 35 |
| XLD Google books - Digital store + External link - Suppressed - Error | 2 |
| XLD Google books - Digital store + Print - Error | 2 |
| XLD Google books - Digital store + Print + External link | 5 |
| XLD Google books - Digital store + Print + External link - Error | 1 |
| XLD Google books + MSD - Digital store + External link | 353 |
| XLD Google books + MSD - Digital store + External link - Error | 16 |
| XLD Marcive - External link | 294,301 |
| XLD Marcive - External link - Error | 6 |
| XLD Marcive - Print + External link | 6 |
| XLD Marcive - Unspecified + External link - Error | 1 |
| XLD MSD - Digital store | 48,810 |
| XLD MSD - Digital store - Error | 274 |
| XLD MSD - Digital store - Suppressed | 3,212 |
| XLD MSD - Digital store - Suppressed - Error | 1 |
| XLD MSD - Digital store + External link - Error | 2 |
| XLD MSD - Digital store + Print | 1 |
| XLD MSD + WW1 - Digital store | 26 |
| XLD other - External link (BLDSS) | 1 |
| XLD other - External link (other) | 27,087 |
| XLD other - External link (other) - Error | 12 |
| XLD Playbills - Digital store | 201 |
| XLD Playbills - Digital store - Error | 1 |
| XLD Web archive - Digital store + External link - Error | 1 |
| XLD Web archive - External link | 238 |
| XLD Web archive - External link - Error | 1 |
| XLD Web archive - Print + External link (other) - Suppressed - Error | 25 |
| XLD Web archive - Unspecified + External link (other) - Suppressed - Error | 3 |
| XLD WW1 - Digital store | 901 |
| XLD WW1 - Digital store - Error | 7 |
| XLD WW1 - Digital store - Suppressed | 11 |

</details>

Finally, the 176 categories were aggregated into broader categories, as follows:

| Category | Number of records |
| -------- | ----------------- |
| Digital + Print holdings + Link | 432 |
| Digital holdings + Link | 378,791 |
| Digital holdings + Link - Suppressed | 103 |
| Print holdings + Link | 448,226 |
| Print holdings + Link - Suppressed | 326 |
| Link only | 474,011 |
| Link only - Suppressed | 84 |
| Any of the above where the record needs to be checked | 303,862 |


Lists of record IDs for each category can be found in [this folder](https://github.com/britishlibrary/BLL01/tree/main/Reports/Categories%20of%20record/Lists%20of%20record%20IDs/IDs%20for%20records%20with%20links).

</details>