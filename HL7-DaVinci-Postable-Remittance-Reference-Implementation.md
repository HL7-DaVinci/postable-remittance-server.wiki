# Summary

This site contains Reference Implementation (RI) for [Postable remittance IG](https://confluence.hl7.org/display/DVP/Postable+Remittance+Technical+Specification) developed by [Athenahealth](https://www.athenahealth.com/).

The [Postable Remittance IG](https://confluence.hl7.org/display/DVP/Postable+Remittance+Technical+Specification) defines FHIR API which allows retrieving a copy of a previously issued remittance documents. Rather than going to a number of different payer/clearinghouse portals or making phone calls to payers, this API is intended to make it simpler for providers/vendors to retrieve a copy of the already issued remittance​

In scenarios where remits are missing due to any reasons, providers/vendors can request a copy of an already issued 835 or paper remit via the API, and payers/clearinghouses will respond with an attachment which is the copy of the HIPAA compliant 835 or pdf of a paper remit that the payer/clearinghouse already issued​.

All data in this implementation are mock data.
Contact [amouradian@athenahealth.com](mailto:amouradian@athenahealth.com) or [cmiao@athenahealth.com](mailto:cmiao@athenahealth.com) for comments on this Reference Implementation


