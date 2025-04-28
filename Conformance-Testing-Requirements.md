# Conformance Testing Requirements
Conformance testing is used to determine if the Device Under Test (DUT) functions according to a defined standard. 

## NG9-1-1 Standard
The standard against which NG9-1-1 functional elements will be tested is the [NENA i3 Standard for Next Generation 9-1-1](https://www.nena.org/page/standards#NENA-STA-010).  i3 is an [ANSI](https://www.ansi.org/) approved, open standard, developed with the contribution of a large community of industry, academic, and public-safety experts.  The current version, Version 3, includes key updates to NG9-1-1 infrastructure to ensure continued support for interoperability on a national and international scale.

### NENA i3 Normative Terminology
The NENA i3 standard specifics requirements, recommendations and optional behavior.  Each of the three categories has specific key words which, when written in all uppercase characters, are normative.  Any of these words used in lower case do not have special significance beyond normal usage.

* Normative Requirements: criteria that must be met to comply with the standard.
  * MUST, SHALL, REQUIRED: means that the definition is an absolute requirement of the specification.
  * MUST NOT, SHALL NOT: means that the definition is an absolute prohibition of the specification.
* Recommendations
  * SHOULD, RECOMMENDED: means that there may exist valid reasons in particular circumstances to ignore a particular item, but the full implications must be undestood and carefully weighed before choosing a different course.
  * SHOULD NOT, NOT RECOMMENDED: means that there may exist valid reasons in particular circumstances when the particular behavior is acceptable or even useful, but the full implications should be understood and the case carefully weighed before implementing any behavior described with this label.
* Options
  * MAY, OPTIONAL: means that an item is truly optional. One vendor may choose to include the item because a particular marketplace requires it or because the vendor feels that it enhances the product while another vendor may omit the same item. An implementation which does not include a particular option “must” be prepared to interoperate with another implementation which does include the option, though perhaps with reduced functionality. In the same vein an implementation which does include a particular option “must” be prepared to interoperate with another implementation which does not include the option (except, of course, for the feature the option provides.)

## Functional Elements (FEs):
This project will initially focus on conformance testing of the following nine Functional Elements (FEs).  The list of Requirements, Recommendations, and Options for each of the FEs was developed in conjunction with the [NG9-1-1 Interoperability Task Force](https://ng911interop.org/).  The files for each FE are listed below:

* LIS - Location Information Server
  * [LIS_Requirements_v240615.xlsx](https://github.com/user-attachments/files/19946489/LIS_Requirements_v240615.xlsx)
* BCF - Border Control Function
  * [I-BCF Requirements.xlsx](https://github.com/user-attachments/files/19946497/I-BCF.Requirements.xlsx)
  * [O-BCF Requirements.xlsx](https://github.com/user-attachments/files/19946517/O-BCF.Requirements.xlsx)
* ESRP - Emergency Services Routing Proxy
  * [ECRF-LVF_Requirements_v250129.xlsx](https://github.com/user-attachments/files/19946535/ECRF-LVF_Requirements_v250129.xlsx)
* ECRF - Emergency Communications Routing Function
  * [ECRF-LVF_Requirements_v250129.xlsx](https://github.com/user-attachments/files/19946542/ECRF-LVF_Requirements_v250129.xlsx)
* LVF - Location Verification Function
  * [ECRF-LVF_Requirements_v250129.xlsx](https://github.com/user-attachments/files/19946542/ECRF-LVF_Requirements_v250129.xlsx)
* PS - Policy Store
  * [PS_Requirements_v250119.xlsx](https://github.com/user-attachments/files/19946553/PS_Requirements_v250119.xlsx)
* BRG - Conference Bridge
  * [BRIDGE_Requirements_v250214.xlsx](https://github.com/user-attachments/files/19946561/BRIDGE_Requirements_v250214.xlsx)
* LOG - Logger
  * [Logging_Service_Requirements_v250214.xlsx](https://github.com/user-attachments/files/19946566/Logging_Service_Requirements_v250214.xlsx)
* CHE - Call Handling Equipment
  * [Call Handling Requirements.xlsx](https://github.com/user-attachments/files/19946575/Call.Handling.Requirements.xlsx)

The initial focus of testing will be on Normative Requirements for these functional elements.  Additional FEs, as well as Recommended and Optional behaviors, will be considered if time and budget permit.