# General information

The configuration file is located in conf/netanalyzer.cfg. Once installed it will be in /etc/netanalyzer/netanalyzer.cfg. The configuration file is organized in sections. 

Each section start with <name> and end by </name> and can be declared in mutiples block. File inclusion is supported using outside any code block the directive:
     include nameofthefile 

Comment are line that start with # or ; or / 

# General section: <General>

Used to specify which analysis are executed by default and configure basic options
Available options:
* advanced=1 used to activate application layer inspection. By default Netanalyzer do not performs it.
## Reporting options
* session=true to performs session analysis
* sessionlimit=x to reports only the first x session. Session are ordered by traffic usage
* host=true;
* hostlimit=10;
* protocol=true;
* protocollimit=10;
* user=true;
* userlimit=10;
* software=true;
* softwarelimit=10;
* error=true;
* errorlimit=10;
* network=true;
* tcpdump=true;

## Output Options

* xml=1 use it to have an output in xml by default (eq to -x option)
* fancy=1 use it to have an stdin output colored by default (eq to -f option)


## Capture Options

* interval=30 set the interval in sec between information reporting
* snaplen=1500 set the maximum length captured by packet.

## Debug Option

debuglevel=1 set the debuglevel to a specific value