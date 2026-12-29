# Awesome Health Privacy & Compliance



[![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists) [![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) [![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) [![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) [![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) [![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) [![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists) [![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ)

## Table of Contents

- [Data Anonymization & De-identification](#data-anonymization-de-identification)
- [Compliance Automation & Safeguards](#compliance-automation-safeguards)
- [Access Control & Audit Telemetry](#access-control-audit-telemetry)
- [Privacy-Preserving Computation](#privacy-preserving-computation)
  - [Differential Privacy](#differential-privacy)
  - [Federated Learning](#federated-learning)
- [Related Awesome Lists](#related-awesome-lists)
- [Contribute](#contribute)
- [License](#license)

> A curated list of resources for health data privacy, HIPAA/GDPR compliance frameworks, medical data de-identification, audit logging, and secure clinical software engineering.

Health data privacy and compliance frameworks safeguard protected health information (PHI) through technical safeguards, differential privacy models, anonymization pipelines, and automated access controls. This list is intended for healthcare security engineers, compliance officers, privacy researchers, and digital health software developers.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Data Anonymization & De-identification

Software tools, algorithms, and pipelines designed to redact protected health information (PHI) and obscure patient identifiers.

- [ARX Data Anonymization Tool](https://github.com/arx-deidentifier/arx) — Comprehensive open-source software for anonymizing sensitive personal data using $k$-anonymity, $l$-diversity, and $t$-closeness models.
- [MIMIC De-identification Pipeline](https://github.com/MIT-LCP/physionet-deid) — Open-source algorithms designed to remove PHI from free-text clinical notes and medical records.
- [Philter](https://github.com/BowersLab/Philter) — Open-source CLI tool using natural language processing to filter and remove PHI from unstructured clinical text.
- [Presidio](https://github.com/microsoft/presidio) — Data protection framework providing automated PII/PHI detection and anonymization modules for text and images.

## Compliance Automation & Safeguards

Frameworks, policy engines, and infrastructure templates designed to meet HIPAA Security Rules, GDPR health provisions, and PIPEDA standards.

- [Open-HIPAA-Checklist](https://github.com/compliance-as-code/content) — Compliance-as-code policies and security automation content for hardening infrastructure to healthcare standards.
- [Aptible HIPAA Guidelines](https://github.com/aptible) — Open reference architectures and deployment configurations for HIPAA-compliant cloud hosting.
- [Compliancy-As-Code Healthcare](https://github.com/GoogleCloudPlatform/pbmm-on-gcp) — Infrastructure blueprints and terraform modules pre-configured for regulatory healthcare compliance.

## Access Control & Audit Telemetry

Logging engines, identity systems, and role-based access architectures engineered for auditability in clinical environments.

- [FHIR AuditEvent Logging Engines](https://github.com/hapifhir/hapi-fhir) — Implementation specifications for generating immutable, standards-compliant FHIR AuditEvent resources.
- [Open-ATNA (Audit Trail and Node Authentication)](https://github.com/openatna) — Open-source implementation of the IHE ATNA profile for secure healthcare audit logging and node authentication.
- [Keycloak Healthcare Extensions](https://github.com/keycloak/keycloak) — Open-source identity and access management configurations tailored for SMART-on-FHIR and OAuth2 healthcare authentication.

## Privacy-Preserving Computation

Frameworks enabling collaborative medical research and machine learning without exposing underlying raw patient datasets.

### Differential Privacy

- [OpenDP](https://github.com/opendp/opendp) — Library of statistical algorithms designed to enable privacy-preserving analysis of sensitive health data using differential privacy.
- [Diffprivlib](https://github.com/IBM/differential-privacy-library) — General-purpose Python library for experimenting with and implementing differentially private machine learning models.

### Federated Learning

- [NVFlare](https://github.com/NVIDIA/NVFlare) — Open-source SDK enabling researchers to collaborate on federated AI models across multi-institutional healthcare networks.
- [Flower (FLwr)](https://github.com/adap/flower) — Friendly federated learning framework designed to train machine learning models securely on distributed clinical data nodes.

## Related Awesome Lists

- [Awesome Health Data Interoperability](https://github.com/brandonhimpfen/awesome-health-data-interoperability) — HL7 FHIR frameworks, medical data models, and integration middleware.
- [Awesome Health Informatics](https://github.com/brandonhimpfen/awesome-health-informatics) — Open-source tools, platforms, and datasets for clinical informatics.
- [Awesome Security](https://github.com/brandonhimpfen/awesome-security) — Comprehensive index of software security, threat modeling, and defensive frameworks.
- [Awesome Privacy](https://github.com/brandonhimpfen/awesome-privacy) — Tools, services, and software supporting personal data protection and privacy rights.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
