Conformance testing is used to determine if the Device Under Test (DUT) functions according to a defined standard. 

# NG9-1-1 Standards
Standards for Next Generation 9-1-1 are published by standards development organizations, such as [ATIS (the Alliance for Telecommunications Industry Solutions)](https://atis.org) and [NENA (the National Emergency Number Association)](https://nena.org). The ATIS standards focus on what happens in service provider networks.  The NENA standards focus on what happens in the ESInet and PSAP/ECC. 

## NENA i3 Standard for Next Generation 9-1-1
The initial focus of this project is on testing conformance to the [NENA i3 Standard for Next Generation 9-1-1](https://www.nena.org/page/standards#NENA-STA-010). The NENA i3 Standard is an [ANSI](https://www.ansi.org/) approved, open standard, developed with the contribution of a large community of industry, academic, and public-safety experts.  The current version, Version 3, includes key updates to NG9-1-1 infrastructure to ensure continued support for interoperability on a national and international scale.

The NENA i3 Standard refers many other standards.  Some are [other NENA standards that are related to i3](https://www.nena.org/page/standards#NENAi3RelatedDocuments), and some are [IETF (Internet Engineering Task Force)](https://www.ietf.org/) RFCs. In particular, many of the protocols used by NG9-1-1 were defined by the IETF, such as SIP (Session Initiation Protocol), HTTP (Hypertext Transfer Protocol, HELD (HTTP-Enabled Location Delivery), LoST (Location to Service Translation), and more. Conformance to the NENA i3 Standard means conformance to these other protocols, too.


## NENA i3 Normative Terminology
The NENA i3 standard specifies mandatory requirements, recommendations, and optional behavior.  Each of the three categories has specific key words which, when written in all uppercase characters, are normative.  Any of these words used in lower case do not have special significance beyond normal usage.

* Mandatory Requirements: criteria that must be met to comply with the standard.
  * MUST, SHALL, REQUIRED: means that the definition is an absolute requirement of the specification.
  * MUST NOT, SHALL NOT: means that the definition is an absolute prohibition of the specification.
* Recommendations
  * SHOULD, RECOMMENDED: means that there may exist valid reasons in particular circumstances to ignore a particular item, but the full implications must be undestood and carefully weighed before choosing a different course.
  * SHOULD NOT, NOT RECOMMENDED: means that there may exist valid reasons in particular circumstances when the particular behavior is acceptable or even useful, but the full implications should be understood and the case carefully weighed before implementing any behavior described with this label.
* Options
  * MAY, OPTIONAL: means that an item is truly optional. One vendor may choose to include the item because a particular marketplace requires it or because the vendor feels that it enhances the product while another vendor may omit the same item. An implementation which does not include a particular option “must” be prepared to interoperate with another implementation which does include the option, though perhaps with reduced functionality. In the same vein an implementation which does include a particular option “must” be prepared to interoperate with another implementation which does not include the option (except, of course, for the feature the option provides.)

# NG9-1-1 Functional Element (FE) Conformance Requirements
This project will initially focus on conformance testing of the following nine Functional Elements (FEs).  The list of Requirements, Recommendations, and Options for each of the FEs was developed in conjunction with the [NG9-1-1 Interoperability Task Force](https://ng911interop.org/).  The files for each FE are listed below:

* LIS - Location Information Server
  * [LIS_Requirements_v240615_copied240428.xlsx](https://github.com/user-attachments/files/19949859/LIS_Requirements_v240615_copied240428.xlsx)
* BCF - Border Control Function
  * [O-BCF Requirements_copied240428.xlsx](https://github.com/user-attachments/files/19949862/O-BCF.Requirements_copied240428.xlsx)
* ESRP - Emergency Services Routing Proxy
  * [ESRP Requirements_copied240428.xlsx](https://github.com/user-attachments/files/19949865/ESRP.Requirements_copied240428.xlsx)
* ECRF - Emergency Communications Routing Function
  * [ECRF-LVF_Requirements_v250129_copied240428.xlsx](https://github.com/user-attachments/files/19949870/ECRF-LVF_Requirements_v250129_copied240428.xlsx)
* LVF - Location Verification Function
  * [ECRF-LVF_Requirements_v250129_copied240428.xlsx](https://github.com/user-attachments/files/19949871/ECRF-LVF_Requirements_v250129_copied240428.xlsx)
* PS - Policy Store
  * [PS_Requirements_v250119_copied240428.xlsx](https://github.com/user-attachments/files/19949872/PS_Requirements_v250119_copied240428.xlsx)
* BRG - Conference Bridge
  * [BRIDGE_Requirements_v250214_copied240428.xlsx](https://github.com/user-attachments/files/19949874/BRIDGE_Requirements_v250214_copied240428.xlsx)
* LOG - Logger
  * [Logging_Service_Requirements_v250214_copied240428.xlsx](https://github.com/user-attachments/files/19949875/Logging_Service_Requirements_v250214_copied240428.xlsx)
* CHE - Call Handling Equipment
  * [Call Handling Requirements_copied240428.xlsx](https://github.com/user-attachments/files/19949855/Call.Handling.Requirements_copied240428.xlsx)


The initial focus of testing will be on Normative Requirements for these functional elements.  Additional FEs, as well as Recommended and Optional behaviors, will be considered if time and budget permit.