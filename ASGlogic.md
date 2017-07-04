### Overview ###

ASGlogic is a logic synthesiser generating a Verilog implementation from an STG specification. The implementation of the state graph construction and equation derivation are based on the ideas from [here](http://www.springer.com/la/book/9783540431527). For technology mapping, we implemented methods presented [here](http://ieeexplore.ieee.org/document/629876/). However, we are still working on enhancing the technology decomposition algorithm. As a main feature, ASGlogic provides a proper reset insertion mechanism. Note that [Eespresso](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1986/734.html) is used for logic minimisation and CSC solving is delegated to [Petrify](http://www.lsi.upc.edu/~jordicf/petrify/) or [PUNF/MPSAT](http://homepages.cs.ncl.ac.uk/victor.khomenko/tools/tools.html).

### Architecure ###

![ASGlogic architecture](https://raw.githubusercontent.com/wiki/hpiasg/asgtools/images/logic.png)

### Links ###

[Repository](https://github.com/hpiasg/asglogic)