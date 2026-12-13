# Supported Services

## 1. Overview

RINAVI uses a version-controlled Service Catalog to organize government-service information, application requirements, supporting evidence, and form templates.

Each service is represented by a structured Service Pack that defines the information needed to prepare an application.

RINAVI currently supports a deliberately narrow set of services. Additional services are introduced only after their requirements, official sources, evidence checklists, and implementation have been reviewed.

## 2. Currently Supported Service

### Income Certificate — Delhi

**Department:** Revenue Department, Government of NCT of Delhi

**Service Platform:** e-District Delhi

**Service Pack Version:** 1.0.0

**Catalog Identifier:** `delhi-income-certificate`

This is the first service supported by RINAVI's V1 Service Catalog.

An income certificate is issued by the Revenue Department and certifies income from all sources. It is commonly requested for scholarships, educational fee concessions, and welfare schemes.

### Official Sources

The service pack references the following official sources:

- [e-District Delhi](https://edistrict.delhigovt.nic.in/)
- [Revenue Department — Income Certificate](https://revenue.delhi.gov.in/revenue/income-certificate)

The service pack records its latest source verification date as **4 December 2026**.

Citizens should always check the official sources for the latest requirements before applying.

## 3. What the RINAVI Service Pack Contains

The Delhi Income Certificate service pack is divided into three major areas.

### 3.1 Application Fields

The application template includes the following fields:

- Applicant name.
- Father's / husband's name.
- Date of birth.
- Gender.
- Residence address.
- Annual income.
- Occupation.
- Purpose of certificate.

Where supported, profile values can populate corresponding application fields.

Other fields must be reviewed and entered by the citizen.

### 3.2 Supporting Evidence Checklist

The service pack defines four evidence groups:

**Identity Proof**

At least one supporting document classified as identity evidence.

**Residence Proof**

At least one supporting document classified as residence or identity evidence.

**Income Evidence**

At least one supporting document classified as income evidence.

**Photograph**

An optional evidence group.

RINAVI checks whether attached documents match the classifications accepted by each group. These checks help organize evidence; they do not establish official eligibility or guarantee that the authority will accept a document.

### 3.3 Official-Channel Guidance

The service pack provides guidance for completing the application through e-District Delhi.

The citizen is responsible for:

1. Registering on the official portal.
2. Selecting the Revenue Department and Income Certificate service.
3. Completing the official application form.
4. Providing the supporting documents requested by the portal.
5. Reviewing and making the official declaration.
6. Submitting the application independently.
7. Saving the application reference number for future tracking.

RINAVI prepares information for this process but does not interact with the portal or submit the application.

## 4. Important Service Information

The current service pack records:

**Application Fee:** No application fee is listed by the official source.

**Indicative Processing Time:** Around 14 days after submission. This is not a guarantee.

**Eligibility:** The official authority determines eligibility and verifies the application. RINAVI does not make an authoritative eligibility decision.

**Document Attestation:** Official information contains differing descriptions of attestation requirements. The service guidance therefore tells citizens to confirm the current requirement on the official portal before uploading documents.

Official requirements may change. Always verify current instructions through the government service itself.

## 5. Candidate Services — Not Yet Available

RINAVI's catalog architecture allows new service packs to be researched and prepared before they are added to the live service catalog.

The following service is currently a candidate.

### Domicile Certificate — Delhi

**Department:** Revenue Department, Government of NCT of Delhi

**Candidate Pack Version:** 0.1.0

**Status:** Research and review candidate — not available in the application.

A draft service pack and supporting research dossier have been prepared for the Delhi Domicile Certificate.

The research covers:

- Eligibility and residence requirements.
- Identity and residence evidence.
- Application form structure.
- Official application channels.
- Supporting declarations.
- Processing-time and fee information.
- Differences between official-source requirements.

The candidate is not yet approved for promotion into the supported service catalog. Additional discovery evidence and the recorded project decision are required.

**Important:** A candidate service pack is not a supported service. It may be incomplete, incorrect, or withdrawn before implementation.

## 6. How New Services Are Added

RINAVI follows a controlled process for expanding its Service Catalog.

### Step 1 — Research

Identify the service and study its official government sources.

### Step 2 — Verify Requirements

Document eligibility information, application fields, supporting documents, declarations, fees, processing information, and any inconsistencies between official sources.

### Step 3 — Prepare a Candidate Pack

Create a structured service definition and versioned application template under the candidate catalog.

### Step 4 — Review and Validate

Review the service information, evidence classifications, source references, and implementation requirements.

### Step 5 — Approve Promotion

The project owner records the decision to add the service.

### Step 6 — Integrate into the Supported Catalog

Move the approved service into the published service catalog and update the corresponding static demonstration in the same change.

A candidate does not become available simply because its research or development is complete.

## 7. Service Coverage Boundaries

The current V1 catalog has the following limitations:

- Only the Delhi e-District Income Certificate service is currently published in the application catalog.
- Other Delhi government services are not automatically supported.
- Other states' e-District services are outside the current service scope.
- DigiLocker integration is not implemented.
- RINAVI does not access government portals or retrieve application information from them.
- RINAVI does not determine final eligibility or guarantee approval.

Every additional service requires its own research, validation, and implementation.

## 8. Suggest a Government Service

Suggestions for additional government services can help guide RINAVI's future development.

Useful suggestions include services that:

- Have complicated document requirements.
- Require repeated information across application forms.
- Are difficult for citizens to understand.
- Have multiple supporting-evidence requirements.
- Involve lengthy or confusing application-preparation processes.

A suggestion does not automatically become a supported service. Each proposal must pass the project's research and review process.

## 9. Official References and Technical Resources

**Official Government Platforms**

- [e-District Delhi](https://edistrict.delhigovt.nic.in/)
- [Delhi Revenue Department](https://revenue.delhi.gov.in/)

**RINAVI Repository**

- [Published Service Catalog](https://github.com/abhinavtie2008/RINAVI/tree/main/catalog/services)
- [Candidate Service Packs](https://github.com/abhinavtie2008/RINAVI/tree/main/catalog/candidates)
- [Delhi Domicile Certificate Research Dossier](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/services/domicile-certificate-delhi.md)
- [Module Registry](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/modules.md)
- [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md)

---

*RINAVI aims to expand government-service coverage carefully, prioritizing verified information and reliable application preparation over simply increasing the number of listed services.*