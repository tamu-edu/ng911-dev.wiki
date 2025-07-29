# Overview
The lab configuration files include information and network configuration details about the lab.

# Location
The lab configuration template files are located in the /templates/lab_configs folder.

Copy the files to a convenient location on your machine that will not be overwritten when you clone the github.

# lab_info.yaml
The lab info file contains identification information about the lab, including:
* Name
* Accreditation status
* Address
* Web site

Edit the file to enter values appropriate for the lab.

# lab_config_\<FEtype\>.yaml
A separate lab_config file exists for each type of FE to be tested using the conformance test suite:
* lab_config_bcf.yaml
* lab_config_bridge.yaml
* lab_config_che.yaml
* lab_config_ecrf_lvf.yaml
* lab_config_esrp.yaml
* lab_config_lis.yaml
* lab_config_log-fe.yaml
* lab_config_log.yaml
* lab_config_ps.yaml

Edit the file that corresponds to the FE-type that will be tested.  For example, if the test suite will be used to test a BCF, then only the lab_config_bcf.yaml file needs to be edited.

Fill in lab-specific information, such as IP addresses, subnet masks, default gateways, FQDNs, DNS servers, communications protocols (HTTP, SIP, ...), ports, transport protocols (TLS, TCP, UDP, ...), and other details.

