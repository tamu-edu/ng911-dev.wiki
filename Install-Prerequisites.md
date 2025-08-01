# sudo
The username that will run the test suite requires sudo privileges.
* Edit the /etc/sudoers file
* Add the username that will be using the test suite.  For example, user Herman Munster, with username hmunster, could be added as follows:
```
hmunster ALL=(ALL:ALL) ALL
```

# Python
[Python](https://www.python.org) is a versatile and easy-to-learn language that lets you work quickly and integrate systems more effectively. The test suite is written in Python.
* Python 3.12.2 or greater is required
* Python PIP is required
  * The test suite installation process uses the Python "pip" command to install python modules defined in:  test_suite/requirements.txt
```
$ sudo apt install python3-full
$ sudo apt install python3-pip   /* this will also install a ton of prereqs! */
```

# SIPp
[SIPp](https://sipp.sourceforge.net) is a free Open Source test tool / traffic generator for the SIP protocol.  It is used by the test suite to send and receive SIP messages.

Install the prerequisites needed to build SIPp.
```
$ sudo apt install -y pkg-config dh-autoreconf ncurses-dev build-essential libgsl27 libgsl-dev libssl-dev libpcap-dev libncurses5-dev libsctp-dev lksctp-tools cmake
```
Select a suitable temporary directory to clone the SIPp repository.  Then clone the SIPp repository and guild SIPp.
```
$ cd <directory>
$ git clone https://github.com/SIPp/sipp.git
$ cd sipp
$ cmake . -DUSE_SSL=1 -DUSE_SCTP=1 -DUSE_PCAP=1 -DUSE_GSL=1
$ make all
$ sudo cp sipp /usr/local/bin
$ sudo make install
```
After installing, you can delete the temporary directory, if desired.

# tshark
[tshark](https://www.wireshark.org) is a network protocol analyzer and the command line version of Wireshark.  It is used by the test suite to capture, filter, and evaluate messages.
```
$ sudo apt install tshark
```
Add the user that will be running the test suite to the wireshark group.  For example, user Herman Munster, with username hmunster, could be added as follows:
```
$ sudo usermod -a -G wireshark hmunster
```
Verify the result
```
$ cat /etc/groups
...
wireshark:x:110:hmunster
...
```