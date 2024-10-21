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
* Whether or not there appear to be errors in the fields and subfields analysed.

176 different categories were found.

<details>

<summary><b>List of categories</b> <i>(click to expand)</i></summary>
ELD + ORR + XLD ejournal - Digital store + External link (BLDSS + other) - Error

ELD + ORR + XLD ejournal - Digital store + Print + External link (BLDSS + other) - Error

ELD + XLD ebook - Digital store + External link (other)

ELD + XLD ejournal - Digital store + External link (BLDSS + OA-J + other) - Error

ELD + XLD ejournal - Digital store + External link (BLDSS + other) - Error

ELD + XLD ejournal - Digital store + External link (BLDSS) - Error

ELD + XLD ejournal - Digital store + Print + External link (BLDSS + other) - Error

ELD + XLD ejournal - Digital store + Print + External link (BLDSS)

ELD + XLD ejournal - Digital store + Print + External link (BLDSS) - Error

ELD + XLD ejournal - External link (BLDSS) - Error

ELD ebook - Digital store

ELD ebook - Digital store - Error

ELD ebook - Digital store - Suppressed

ELD ebook - Digital store - Suppressed - Error

ELD ebook - Digital store + External link

ELD ebook - Digital store + External link - Error

ELD ebook - Digital store + External link - Suppressed

ELD ebook - Digital store + External link - Suppressed - Error

ELD ebook - Digital store + Print

ELD ebook - Digital store + Print + External link (BLDSS)

ELD ebook - Digital store + Print + External link (BLDSS) - Error

ELD ebook - Digital store + Print + External link (other) - Error

ELD ejournal - Digital store

ELD ejournal - Digital store - Error

ELD ejournal - Digital store - Suppressed

ELD ejournal - Digital store - Suppressed - Error

ELD ejournal - Digital store + External link (BLDSS + OA-J + other) - Error

ELD ejournal - Digital store + External link (BLDSS + OA-J)

ELD ejournal - Digital store + External link (BLDSS + OA-J) - Error

ELD ejournal - Digital store + External link (BLDSS + other) - Error

ELD ejournal - Digital store + External link (BLDSS + other) - Suppressed

ELD ejournal - Digital store + External link (BLDSS)

ELD ejournal - Digital store + External link (OA-C)

ELD ejournal - Digital store + External link (OA-J + other) - Error

ELD ejournal - Digital store + External link (OA-J)

ELD ejournal - Digital store + External link (OA-J) - Error

ELD ejournal - Digital store + External link (OA-M)

ELD ejournal - Digital store + External link (other) - Error

ELD ejournal - Digital store + External link (other) - Suppressed - Error

ELD ejournal - Digital store + Print

ELD ejournal - Digital store + Print + External link (BLDSS + OA-J + other) - Error

ELD ejournal - Digital store + Print + External link (BLDSS + OA-J)

ELD ejournal - Digital store + Print + External link (BLDSS + other) - Error

ELD ejournal - Digital store + Print + External link (BLDSS)

ELD ejournal - Digital store + Print + External link (BLDSS) - Error

ELD ejournal - Digital store + Print + External link (OA-J + other) - Error

ELD ejournal - Digital store + Print + External link (other) - Error

ELD ejournal - External link (BLDSS + OA-J)

ELD ejournal - External link (BLDSS + other) - Error

ELD ejournal - External link (BLDSS)

ELD ejournal - External link (OA-J + other) - Error

ELD ejournal - External link (OA-J)

ELD ejournal - External link (other) - Error

ELD ejournal - External link (other) - Suppressed - Error

ELD ejournal - Print

ELD ejournal - Print - Suppressed

ELD ejournal - Print + External link (BLDSS + other) - Error

ELD ejournal - Print + External link (BLDSS)

ELD emap - Digital store - Suppressed

ELD escore - Digital store

ELD escore - External link (other) - Error

NO RESOURCE

NO RESOURCE - Suppressed

NO RESOURCE - Suppressed - Error

ORR - External link

ORR - External link - Error

ORR - Print + External link

ORR - Unspecified + External link (other) - Error

ORR + XLD ejournal - Print + External link (BLDSS)

Print

Print - Error

Print - Suppressed

Print - Suppressed - Error

Print + External link (BLDSS + OA-J)

Print + External link (BLDSS + other) - Error

Print + External link (BLDSS)

Print + External link (BLDSS) - Error

Print + External link (BLDSS) - Suppressed

Print + External link (BLDSS) - Suppressed - Error

Print + External link (other)

Print + External link (other) - Error

Print + External link (other) - Suppressed - Error

Unspecified - Digital store

Unspecified - Digital store - Error

Unspecified - Digital store - Suppressed - Error

Unspecified - Digital store + External link (BLDSS) - Error

Unspecified - Digital store + External link (other) - Error

Unspecified - Digital store + External link (other) - Suppressed - Error

Unspecified - Digital store + Print

Unspecified - Digital store + Print - Suppressed

Unspecified - Digital store + Print + External link (BLDSS) - Error

Unspecified - Digital store + Print + External link (other) - Error

Unspecified - External link (BLDSS + OA-J + other) - Error

Unspecified - External link (BLDSS + OA-J)

Unspecified - External link (BLDSS + OA-J) - Error

Unspecified - External link (BLDSS + other) - Error

Unspecified - External link (BLDSS)

Unspecified - External link (BLDSS) - Suppressed

Unspecified - External link (OA-C)

Unspecified - External link (OA-J + other) - Error

Unspecified - External link (OA-J)

Unspecified - External link (OA-J) - Error

Unspecified - External link (OA-J) - Suppressed

Unspecified - External link (OA-M + other) - Error

Unspecified - External link (OA-M)

Unspecified - External link (OA-M) - Error

Unspecified - External link (other) - Error

Unspecified - External link (other) - Error - Suppressed

Unspecified - Unspecified + External link (other) - Error

Unspecified - Unspecified + External link (other) - Suppressed - Error

VDEP - Suppressed  - Error

XLD Datasets - External link

XLD Datasets - External link - Error

XLD Datasets - External link - Suppressed

XLD Datasets - External link - Suppressed - Error

XLD datasets - Print + External link - Error

XLD DCW - Digital store

XLD DCW - Digital store - Error

XLD DCW - Digital store - Suppressed

XLD DCW - Digital store + Print

XLD DCW + Google books - Digital store + External link

XLD DCW + Google books - Digital store + External link - Error

XLD ebook - External link (other)

XLD ejournal - Digital store + Print + External link (BLDSS) - Error

XLD ejournal - External link (BLDSS + other) - Error

XLD ejournal - External link (BLDSS)

XLD ejournal - External link (BLDSS) - Error

XLD ejournal - Print + External link (BLDSS + other) - Error

XLD ejournal - Print + External link (BLDSS)

XLD ejournal - Print + External link (BLDSS) - Error

XLD ejournal - Print + External link (other) - Error

XLD emap (georeferencer) - External link

XLD emap (georeferencer) - External link - Error

XLD Ethos - Print

XLD Ethos - Print - Error

XLD Ethos - Print - Suppressed

XLD Ethos - Print - Suppressed - Error

XLD Ethos - Print + External link

XLD Ethos - Print + External link - Error

XLD Ethos - Print + External link - Suppressed

XLD EU Bookshop - External link

XLD EU Bookshop - External link - Error

XLD EU Bookshop - Print + External link

XLD Google books - Digital store + External link

XLD Google books - Digital store + External link - Error

XLD Google books - Digital store + External link - Suppressed

XLD Google books - Digital store + External link - Suppressed - Error

XLD Google books - Digital store + Print - Error

XLD Google books - Digital store + Print + External link

XLD Google books - Digital store + Print + External link - Error

XLD Google books + MSD - Digital store + External link

XLD Google books + MSD - Digital store + External link - Error

XLD Marcive - External link

XLD Marcive - External link - Error

XLD Marcive - Print + External link

XLD Marcive - Unspecified + External link - Error

XLD MSD - Digital store

XLD MSD - Digital store - Error

XLD MSD - Digital store - Suppressed

XLD MSD - Digital store - Suppressed - Error

XLD MSD - Digital store + External link - Error

XLD MSD - Digital store + Print

XLD MSD + WW1 - Digital store

XLD other - External link (BLDSS)

XLD other - External link (other)

XLD other - External link (other) - Error

XLD Playbills - Digital store

XLD Playbills - Digital store - Error

XLD Web archive - Digital store + External link - Error

XLD Web archive - External link

XLD Web archive - External link - Error

XLD Web archive - Print + External link (other) - Suppressed - Error

XLD Web archive - Unspecified + External link (other) - Suppressed - Error

XLD WW1 - Digital store

XLD WW1 - Digital store - Error

XLD WW1 - Digital store - Suppressed
</details>