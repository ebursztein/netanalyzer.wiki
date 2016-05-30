# What is NetAnalyzer ?

NetAnalyzer is a multithreaded portable stateful Network passive monitor that is used to troubleshoot and analyze network behavior. In short NetAnalyzer is an hybrid software between a Sniffer and an IDS. It can be view as the middle term : it does not report all packets data as a sniffer but it report more information than an IDS. As them it works by passively watching traffic seen on a network link or by reading a pcap file. It is written in C and the output is either in human readable format or XML.

# Why creating NetAnalyzer ?

NetAnalyzer was created to fill the gap between packet sniffer and NIDS. Packet sniffer does not provide enough abstraction to study network behavior whereas IDS alerts does not provide enought low level information because they focus on attack. Netanalyzer share many technique used in NIDS. For instance ituse a signature engine but the language used is inspired by Nmap because it goal is to grab informations from network flows. The most closest softs to NetAnalyzer are probably traffic reporter such as NTOP or Iptraff but they do not performs application layer advanced inspection as the one performed by NetAnalyzer. They do not either offers all the view that netanalyzer has.

Netanalyzer was designed to be as flexible as possible. It main quality is its ability to reports information from multiple perspectives to help you to understand your network. For example it can passively maps the softwares present on the network (-M) or provides advanced information about running network flow (-F -A). If you want you can also make him warn you when a specific software is used on the network. For example a vulnerable version or a forbidden one.

# Key features

What makes netanalyzer unique is the availability of the following features:

* Flexibility and customizability of the analysis and information reporting through the use of a Signature engine
* Advanced protocol identification that use payload pattern and discriminator classifier
* stateful session analysis to prevents traffic injection and reports tampering.
* Multiples types of analysis available
* High performance thank's to the use of a multi-threaded architecture
* Modular Reporting

# Available reports

Figuring out why a network behave a way or an other requires to analyze the network from multiple perspective ranging from hosts, to protocol to errors . For instance finding who exhaust all the bandwidth requires to focus on the host perspective, where as setuping the Q.O.S. requires to focus on the protocols usage one. That is why NetAnalyzer offers the following perspectives to provide you the exact information you need:

* Network overview
* Network Sessions (not only TCP)
* Hosts present on the network
* Network Protocols
* Errors detected on the network
* Users off the network