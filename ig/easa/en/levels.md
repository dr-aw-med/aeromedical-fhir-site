# Three levels, three recipients - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Three levels, three recipients

### Three levels, three recipients

A single examination produces different documents depending on **who receives them**. The further the recipient is from care, the less the document carries. The level is a mandatory extension of the document (`DisclosureLevel`), and invariants prevent it from carrying what its recipient must not receive.

| | | | |
| :--- | :--- | :--- | :--- |
| `eamr-notification` | the European repository**EAMR**,**class 1 only** | administrative data of the certificate;**no medical data** | `ARA.MED.160(b)` |
| `certificate` | the**licensing authority**; for the cabin crew report, the**competent authority** | the certificate or the report, with the limitation**codes** | `ARA.MED.130`,`ATCO.AR.F.005`,`MED.C.030` |
| `referral-file` | **only the assessor designated**for the class | the relevant medical documentation | `MED.A.050`,`ATCO.MED.A.050` |

#### Level 1 — the EAMR notification

`ARA.MED.160(b)` (**Easy Access Rules for Aircrew**, Regulation (EU) No 1178/2011, Nov 2025, Annex VI (Part-ARA), [https://www.easa.europa.eu/en/downloads/115485/en](https://www.easa.europa.eu/en/downloads/115485/en)) limits the exchange to holders of and applicants for a **class 1** certificate: "For the purposes of medical certification and oversight of applicants for and holders of **class 1** medical certificates…". The certificate data exchanged are, according to `(b)(2)`:

> "date of the medical examination […] ; dates of issuing and of expiration of the class 1 medical certificate; place of the examination; **status of limitations**; status of that certificate (new, released, suspended or revoked); unique reference number of the medical assessor of the licensing authority; AME or AeMC issuing that certificate and of its competent authority."

🔑 The text says **"status of limitations"**, not the limitations: the repository learns **that there are some**, not which ones. The model carries this with two booleans, `LimitationPresence` and `AdverseDecisionPresence`, and the invariant `eamr-no-medical-data` rejects, at this level, any examination result and any limitation code. The invariant `eamr-class-1-only` rejects a notification that carries a class other than class 1.

#### Level 2 — the certificate, or the cabin crew report

The recipient is the licensing authority; for the cabin crew report (`MED.C.030`), the competent authority. The document carries the limitation **codes**, in **one place only** (the `limitations` section), and the validity periods **per class** (`AeromedicalValidity`): the format in `ARA.MED.130(a)(9)` provides for up to four expiry dates on a single certificate.

Cabin crew do **not** receive a certificate: `MED.C.030` issues them a **cabin crew medical report**. The invariant `pnc-report` enforces this; `certificate-class` enforces the converse.

**A single profile — editor's decision (Medcore SAS), 25 November 2026.** The cabin crew report is a **document type** at the `certificate` level, in the single profile `AeromedicalDocument`: no child profile. Its outcome is **`fit` or `unfit`**, as in `MED.C.030(b)` (invariant `pnc-outcome-fit-or-unfit`); its limitations are read in the `limitations` section. The **nationality** (FHIR R4 extension `patient-nationality`, on `AircraftCrewMember`) and the **State of the assessment** (`examination-event`, element `state`) are single elements, common to pilots and cabin crew (`ARA.MED.130(a)(5)`; `AMC1 MED.C.030(b)(1)` and `(4)`).

#### Level 3 — the referral file

`MED.A.050` (**Easy Access Rules for Aircrew**, Regulation (EU) No 1178/2011, Nov 2025, Annex IV (Part-MED), [https://www.easa.europa.eu/en/downloads/115485/en](https://www.easa.europa.eu/en/downloads/115485/en)):

> "(a) If an applicant for a class 1 or class 2 medical certificate is referred to the medical assessor of the licensing authority in accordance with point MED.B.001, the AeMC or AME shall transfer the relevant medical documentation to the licensing authority. (b) If an applicant for a LAPL medical certificate is referred to an AME or AeMC in accordance with point MED.B.001, the GMP shall transfer the relevant medical documentation to the AeMC or AME."

The recipient **depends on the class**: the medical assessor of the authority for classes 1 and 2, the AME or the AeMC for the LAPL. This is the only level that carries the examination report (`AeromedicalExamReport`).

#### How the invariants are checked

The invariants of this guide are evaluated by the HL7 validator at every build: each ordinary example must validate without error, and each **negative** example — invalid on purpose — must fail on the invariant it is meant to trigger. The negative examples are published among the examples of this guide and are named `Negative…`.

