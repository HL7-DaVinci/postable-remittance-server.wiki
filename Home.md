# HL7 DaVinci Postable Remittance Reference Implementation
 
## Business Context
The intent of this project is to create a Postable Remittance (Remit) FHIR API to retrieve a copy of a previously issued remittance. Rather than going to a number of different payer/clearinghouse portals or making phone calls to payers, this API is intended to make it simpler for providers/vendors to retrieve a copy of the already issued remittance​

In scenarios where remits are missing due to any reasons, providers/vendors can request a copy of an already issued 835 or paper remit via the API, and payers/clearinghouses will respond with an attachment which is the copy of the HIPAA compliant 835 or pdf of a paper remit that the payer/clearinghouse already issued​

## Summary

[Athenahealth](https://www.athenahealth.com/) is providing Reference Implementation (RI) for Postable remittance IG ([Tech Specification](https://confluence.hl7.org/display/DVP/Postable+Remittance+Technical+Specification)). This document outlines design specification for RI.
