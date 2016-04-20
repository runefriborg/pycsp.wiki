The PyCSP project is an on-going project to bring CSP (Communicating Sequential Processes) to Python.

It was started in 2006 and is still under active development.
Bug reports and suggestions for new features are most welcome.

# News #
## 2016-04-20 ##

Released PyCSP v0.9.2 with support for Python 3.x. Download the stable release [here](https://github.com/runefriborg/pycsp/releases).

The documentation on this website is updated to focus on the latest stable release 0.9.2 PyCSP version.

```
wget https://github.com/runefriborg/pycsp/archive/v0.9.2.tar.gz
tar -zxf v0.9.2.tar.gz
cd pycsp-0.9.2
sudo python setup.py install
```

# PyCSP Provides #

  * A flexible CSP library for Python
  * Synchronous communication
  * Buffered channels
  * Multiple process types such as, greenlets, threads, processes and remote processes
  * Both input and output guards supported in external choice (Alts)
  * A single any-to-any channel type
  * Mobile channel-ends
  * Retire and poison signals for shutting down networks nicely
  * A channel which can communicate using inter-process communication as well as sockets.
  * A PyCSP providing local and distributed communication using only standard python modules bundled with CPython
  * NAT traversal
  * Tracing PyCSP executions to a log file, for later visualisation

# Project Plan #
  * Add visualisation of tracing information for hosts, when using distributed communication
  * Release the prototyped implementation from the "Scaling PyCSP" paper.

# Getting Started #

The best way to get started on PyCSP is through the tutorials:

  * [First Glimpse](Getting_Started_With_PyCSP)
    * [Installation and Basics](Getting_Started_With_PyCSP)
    * [Buffering and External Choice](Getting_Started_With_PyCSP_2)
    * [Controlling Termination](Getting_Started_With_PyCSP_3)
    * [A Scalable Webserver](Getting_Started_With_PyCSP_4)
  * [Various Process Types](Getting_Started_With_Other_Processes)
  * [The Trace Module](Getting_Started_With_Tracing)
  * [Distributed Channels](Getting_Started_With_Parallel)
  * [Some Syntactic Sugar](Getting_Started_With_Syntactic_Sugar)

Documentation on all parts of PyCSP: [Reference documentation](PyCSP_0_9_2_Reference)

Example:

<img src='http://pycsp.googlecode.com/files/animate_sink.gif' width='250' height='250' align='right'>

<pre><code>import sys<br>
from pycsp.parallel import *<br>
<br>
@process<br>
def source(chan_out):<br>
    for i in range(10):<br>
        chan_out("Hello world (%d)\n" % (i))<br>
    retire(chan_out)<br>
    <br>
@process<br>
def sink(chan_in):<br>
    while True:<br>
        sys.stdout.write(chan_in())<br>
<br>
chan = Channel()<br>
Parallel(<br>
    5 * source(-chan),<br>
    5 * sink(+chan)<br>
)<br>
<br>
shutdown()<br>
</code></pre>


<h1>Related publications</h1>

<ul><li>Friborg, Rune Møllegaard ; Bjørndalen, John Markus ; Vinter, Brian. <i><a href='http://www.wotug.org/papers/CPA-2013/Friborg13/Friborg13.pdf'>Scaling PyCSP</a></i>. Communicating Process Architectures 2013 : WoTUG-35, Proceedings of the 35st WoTUG Technical Meeting (CPA-13). Edinburgh, Scotland.</li></ul>

<ul><li>Friborg, Rune Møllegaard ; Vinter, Brian. <i><a href='http://www.wotug.org/papers/CPA-2011/FriborgVinter11/FriborgVinter11.pdf'>Verification of a Dynamic Channel Model using the SPIN Model Checker</a></i>. Communicating Process Architectures 2011 : WoTUG-33, Proceedings of the 33st WoTUG Technical Meeting (CPA-11). Limerick, Ireland.</li></ul>

<ul><li>Friborg, Rune Møllegaard ; Vinter, Brian. <i><a href='http://dx.doi.org/10.1016/j.jocs.2011.02.001'>Rapid development of scalable scientific software using a process oriented approach</a></i>. Journal of Computational Science</li></ul>

<ul><li>Friborg, Rune Møllegaard ; Vinter, Brian ; Bjørndalen, John Markus. <i><a href='http://www.humanpub.org/ijipm/ppl/7-IJIPM1-054050.pdf'>PyCSP - controlled concurrency</a></i>. International Journal of Information Processing and Management, Volume 1, Number 2, October 2010</li></ul>

<ul><li>Vinter, Brian ; Bjørndalen, John Markus ; Friborg, Rune Møllegaard. <i><a href='http://www.wotug.org/papers/CPA-2009/Vinter09/Vinter09.pdf'>PyCSP Revisited</a></i>. Communicating Process Architectures 2009 : WoTUG-32, Proceedings of the 32st WoTUG Technical Meeting (CPA-09). Eindhoven, The Netherlands.</li></ul>

<ul><li>Friborg, Rune Møllegaard ; Bjørndalen, John Markus ; Vinter, Brian. <i><a href='http://www.wotug.org/papers/CPA-2009/Friborg09/Friborg09.pdf'>Three Unique Implementations of Processes for PyCSP</a></i>. Communicating Process Architectures 2009 : WoTUG-32, Proceedings of the 32st WoTUG Technical Meeting (CPA-09). Eindhoven, The Netherlands.</li></ul>

<ul><li>Friborg, Rune Møllegaard ; Vinter, Brian. <i><a href='http://www.wotug.org/paperdb/send_file.php?num=241'>CSPBuilder - CSP based Scientific Workflow Modelling</a></i>. Communicating Process Architectures 2008 : WoTUG-31, Proceedings of the 31st WoTUG Technical Meeting (CPA-08). York, UK.</li></ul>

<ul><li>Bjørndalen, John Markus ; Sampson, Adam T. <i><a href='http://www.cs.uit.no/~johnm/publications/pdf/bjorndalen2008process-oriented.pdf'>Process-Oriented Collective Operations</a></i>. Communicating Process Architectures 2008 : WoTUG-31, Proceedings of the 31st WoTUG Technical Meeting (CPA-08). York, UK.</li></ul>

<ul><li>Bjørndalen, John Markus ; Vinter, Brian ; Anshus, Otto. <i><a href='http://www.wotug.org/paperdb/send_file.php?num=216'>PyCSP - Communicating Sequential Processes for Python</a></i>. Communicating Process Architectures 2007 : WoTUG-30, Proceedings of the 30st WoTUG Technical Meeting (CPA-07). Surrey, UK.