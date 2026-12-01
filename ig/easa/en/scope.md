# Scope and regulatory basis - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Scope and regulatory basis

### Scope and regulatory basis

Each class covered has its explicit regulatory basis, re-read in the text. The four regulations are not interchangeable, and their differences are modelled rather than smoothed over.

#### The four regulations

| | | |
| :--- | :--- | :--- |
| **(EU) No 1178/2011** | **IV — Part-MED** | fitness of pilots (classes 1, 2, LAPL) and of cabin crew (Subpart C) |
| **(EU) No 1178/2011** | **VI — Part-ARA, subpart MED** | authority side:**format of the certificate**(`ARA.MED.130`),**EAMR**(`ARA.MED.160`), record-keeping (`ARA.MED.150`), referral (`ARA.MED.125`), limitation/suspension/revocation (`ARA.MED.126`) |
| **(EU) No 1178/2011** | **V — Part-CC** | the**cabin crew attestation**(`CC.CCA.100`), its privileges (`CC.GEN.025`) |
| **(EU) 2015/340** | **IV — Part-ATCO.MED** | fitness of air traffic controllers (class 3) |
| **(EU) 2015/340** | **II — Part-ATCO.AR, section F** | **format of the class 3 certificate**(`ATCO.AR.F.005`),**forms**(`ATCO.AR.F.020`) |

⚠️ **The format of a certificate is never in the "MED" part.** On the pilot side it is in Part-ARA (Annex VI), on the controller side in Part-ATCO.AR (Annex II). A "Part-MED" reference for the format would be wrong, and it is an easy mistake.

#### What the regulations do not share

🔴 **The validity periods.**

| | | |
| :--- | :--- | :--- |
| 1 | 12 months;**6 months**if single-pilot commercial with passengers having reached the age of 40, or having reached the age of 60 | `MED.A.045(a)(1)`and`(a)(2)` |
| 2 | 60 months up to 40 (ceases to be valid after the holder reaches the age of 42); 24 months from 40 to 50 (ceases to be valid after the holder reaches the age of 51); 12 months after 50 | `MED.A.045(a)(3)` |
| LAPL | 60 months up to 40 (ceases to be valid after the holder reaches the age of 42); 24 months after | `MED.A.045(a)(4)` |
| **3** | **24 months; 12 months having reached the age of 40, ceases to be valid after the holder reaches the age of 41** | `ATCO.MED.A.045(a)(1)`and`(a)(2)` |
| Cabin crew | **ceiling of 60 months**— "at intervals of**maximum**60 months" | `MED.C.005(b)` |

Class 1, word for word — `MED.A.045(a)(1)` and `(a)(2)`, **Easy Access Rules for Aircrew**, Nov 2025, Annex IV (Part-MED), page 1454 of 1870 ([https://www.easa.europa.eu/en/downloads/115485/en](https://www.easa.europa.eu/en/downloads/115485/en)):

> "(1) Class 1 medical certificates shall be valid for a period of 12 months. (2) By derogation from point (1), the period of validity of class 1 medical certificates shall be 6 months for licence holders who: (i) are engaged in single-pilot commercial air transport operations carrying passengers and have reached the age of 40; (ii) have reached the age of 60."

⚠️ **The cabin crew figure is a CEILING, not a periodicity.** The European text sets a maximum; a national authority may require less, and several do. Software that rendered "60 months" as a due date would invent a date that the authority does not issue.

🔴 **The lists of limitations.** Three official lists, distinct, and the shared codes do not have the same label depending on the regulation. See [Terminology](terminology.md).

🔴 **The recipient of a referral.** See [Three levels](levels.md).

#### One document, and two axes that are not one

The model has **only one** fitness document profile. What varies is carried by mandatory extensions:

* the **class** — at least one, and as many as the certificate covers;
* the **document type** — medical certificate, or cabin crew medical report. **Determined by the class**, and an invariant checks it;
* the **disclosure level** — which sets the recipient and therefore the content.

And two axes that the earlier version conflated are now separate:

| | | |
| :--- | :--- | :--- |
| **document status** | `new`,`released`,`suspended`,`revoked` | `ARA.MED.160(b)(2)`, word for word |
| **type of visit** | `initial`,`revalidation`,`renewal` | `MED.A.040(b)`,`MED.A.045(b)`,`MED.A.045(c)` |

A certificate issued **on revalidation** and then **suspended** needs both. With a single code set, one had to choose.

