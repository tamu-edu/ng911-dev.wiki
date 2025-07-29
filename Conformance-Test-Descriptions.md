Test Descriptions (TDs) are the interim step between Requirements and Test Cases:

Requirements --> ***Test Descriptions*** --> Test Cases

TDs are complete descriptions of a test case, written in plain English. They guide the test case software developer when writing the code. They can also be used by anyone to understand WHAT is being tested and HOW it is being tested.

## Location
TDs can be found in the [Code](https://github.com/tamu-edu/ng911-dev) section of the repository, in the "test_descriptions" folder.  They are organized by functional element type.

## Contents
The test descriptions for the NG9-1-1 project use the following outline:

* Overview
  * Summary
    * A one sentence summary of the test.
  * Description
    * A high-level description of what the test does, what types of variants are included, and description of the test steps.
  * Transport Types
    * Describes which transport protocols (UDP, TCP, TLS, ...) are used and why.
  * References
    * Requirements
      * A list of the conformance requirement ID(s) covered by this test description.
    * Test Case
      * The test case ID that corresponds to this test description.
* Configuration
  * Test System Interfaces
    * Identifies which FEs the test system will emulate, which interfaces will be used, and how they are connected to the IUT.  
  * Implementation Under Test Interfaces
    * Identifies which interface(s) on the FE will be used and which interface(s) they are connected to on the test system.
  * Connectivity Diagram
    * A diagram representation of how the FE is connected to the test system, including the interface names for each.
* Pre-Test Conditions
  * Test System
    * Describes the state of the test system prior to executing the test
  * Implementation Under Test
    * Describes the state of the IUT prior to executing the test
* Test Sequence
  * Test Preamble
    * The sequences of steps to follow to make the test system and IUT ready for the Test Body.  For example, this might include setting up a call, so the Test Body can test a call transfer.
  * Test Body
    * Variations
      * A list of the variations of the test to be run.  For example, a proper SIP INVITE, plus multiple improper INVITES (missing header fields, etc.).
    * Stimulus
      * The stimulus used by the test system to provoke a response by the IUT.
    * Response
      * The expected response by the IUT.
    * Verdict
      * The rules for declaring a PASS or FAIL verdict.
  * Test Postamble
      * The sequence of steps to follow to return the test system and IUT to the post-test conditions.
* Post-Test Conditions
  * Describes the state of the IUT after executing the test.
* Sequence Diagrams
  * A "ladder" diagram showing the packet sequence between the test system and the IUT.
* Comments
  * General comments, plus version and date information.
* Footnotes
  * References to other tools and documentation.



  

