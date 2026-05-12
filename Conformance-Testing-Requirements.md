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
  * SHOULD, RECOMMENDED: means that there may exist valid reasons in particular circumstances to ignore a particular item, but the full implications must be understood and carefully weighed before choosing a different course.
  * SHOULD NOT, NOT RECOMMENDED: means that there may exist valid reasons in particular circumstances when the particular behavior is acceptable or even useful, but the full implications should be understood and the case carefully weighed before implementing any behavior described with this label.
* Options
  * MAY, OPTIONAL: means that an item is truly optional. One vendor may choose to include the item because a particular marketplace requires it or because the vendor feels that it enhances the product while another vendor may omit the same item. An implementation which does not include a particular option “must” be prepared to interoperate with another implementation which does include the option, though perhaps with reduced functionality. In the same vein an implementation which does include a particular option “must” be prepared to interoperate with another implementation which does not include the option (except, of course, for the feature the option provides.)

# NG9-1-1 Functional Element (FE) Conformance Requirements
This project will initially focus on conformance testing of the following nine Functional Elements (FEs).  

## System Conformance Statement / Implementation Conformance Statement (SCS/ICS)
The System Conformance Statement / Implementation Conformance Statement (SCS/ICS) spreadsheets contain the same requirements that were originally identified in conjunction with the [NG9-1-1 Interoperability Task Force](https://ng911interop.org/) (ITF). The original spreadsheets (below) have been combined into a single workbook that can be used by the ITF and the ISO test lab.  The ITF uses the full spreadsheets.  The ISO test lab will use a portion of the spreadsheets.  The use of the same spreadsheets for both activities creates a "single source of truth".

The SCS/ICS contains the following enhancements:
* Consolidates the individual requirements spreadsheets above into a single workbook, containing
  * An "Instructions" tab, which tells the user how to fill out the rest of the workbook
  * An "SCS" tab, which is the System Conformance Statement that the lab client will fill out for each system tested
  * Separate "ICS" tabs for each functional element.  These are the Implementation Conformance Statements. It is possible for a System to have more than one Implementation. For example, a vendor might choose to include both ESRP and Policy Store functionality in one system.
    * All mandatory requirements for FE type "XXX" can be found on the ICS_XXX tab.
    * These have been reviewed, deduped, and categorized for test implementation
  * Recommended and optional requirements can be found on the RO_* tabs. They have not yet been reviewed in detail.
  * Requests for clarification that were sent to the i3 committee are incorporated as they come back.
* Added "Happy Path" prioritization and notes
  * These tests focus on validating that the main call flow occurs correctly
* The SCS and ICS_* tabs are set up for use by the ISO test lab
  * By hiding the columns to the right of the "Conform Y/N" column, and the rows at the bottom that are not applicable (such as "Out of Scope", "Deleted", etc.) it is ready for a lab client to fill in.
* Tallies some statistics about numbers of requirements for each FE and overall in the Stats tab.

This document is actively being updated.  New versions will be posted as major changes are completed. The initial focus of testing will be on Mandatory Normative Requirements for these functional elements.  Additional FEs, as well as Recommended and Optional behaviors, will be considered if time and budget permit.

SCS/ICS (Excel format):
* [SCS_ICS_v260512.wiki.xlsx](https://github.com/user-attachments/files/27656028/SCS_ICS_v260512.wiki.xlsx)
[SCS_ICS_v260512.wiki.xlsx](https://github.com/user-attachments/files/27656028/SCS_ICS_v260512.wiki.xlsx)



## Original Requirements Spreadsheets from the Interoperability Task Force (ITF)
The following lists of Requirements, Recommendations, and Options for each of the FEs was developed in conjunction with the [NG9-1-1 Interoperability Task Force](https://ng911interop.org/).  These lists were SUPERSEDED by the combined SCS/ICS linked above, but are kept here for historical reference. The files for each FE are listed below:

* LIS - Location Information Server
  * [LIS_Requirements_v20250813.xlsx](https://github.com/user-attachments/files/21757284/LIS_Requirements_v20250813.xlsx)
* BCF - Border Control Function
  * [BCF_Requirements_v20250813.xlsx](https://github.com/user-attachments/files/21757289/BCF_Requirements_v20250813.xlsx)
* ESRP - Emergency Services Routing Proxy
  * [ESRP Requirements_v20250813.xlsx](https://github.com/user-attachments/files/21757298/ESRP.Requirements_v20250813.xlsx)
* ECRF - Emergency Communications Routing Function
  * [ECRF-LVF_Requirements_v20250813.xlsx](https://github.com/user-attachments/files/21757301/ECRF-LVF_Requirements_v20250813.xlsx)
* LVF - Location Verification Function
  * [ECRF-LVF_Requirements_v20250813.xlsx](https://github.com/user-attachments/files/21757301/ECRF-LVF_Requirements_v20250813.xlsx)
* PS - Policy Store
  * [PS_Requirements_v20250813.xlsx](https://github.com/user-attachments/files/21757310/PS_Requirements_v20250813.xlsx)
* BRG - Conference Bridge
  * [BRG_Requirements_v20250813.xlsx](https://github.com/user-attachments/files/21757312/BRG_Requirements_v20250813.xlsx)
* LOG - Logger
  * [LOG_Requirements_v20250813.xlsx](https://github.com/user-attachments/files/21757313/LOG_Requirements_v20250813.xlsx)
* CHE - Call Handling Equipment
  * [CHE_Requirements_v20250813.xlsx](https://github.com/user-attachments/files/21757318/CHE_Requirements_v20250813.xlsx)

