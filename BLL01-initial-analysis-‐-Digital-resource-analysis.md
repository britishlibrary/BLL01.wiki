# Digital resource analysis

> [!NOTE]  
> "Print" is used here as shorthand for physical resources; audio recordings, etc. are therefore included as 'print' material.

## Overview

The aim of this exercise is to identify which records describe material which is _linked to_ (as opposed to stored on site).

### Criteria

A record should have:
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
| Legal deposit e-book (with link) | Yes<br/>Subfield $c should contain DRT<br/>Subfield $j should start "ELD.DS" | Yes<br/>Subfield $x not normally present | `$aELD$bebook` | `$aLD-ebooks` | |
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

The following values were found in field 869. Erroneous values are marked with a red exclamation mark (❗).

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