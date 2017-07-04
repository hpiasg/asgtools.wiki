### Overview ###

ASGresyn implements the resynthesis procedure as described [here](http://ieeexplore.ieee.org/document/7584899/), i.e. it generates an optimised Verilog netlist from a Breeze specification. 

### Architecture ###

The figure shows the internal architecture of this tool. The central operation is the splitting of the handshake (HS-)components into control and data path. The Data Path Generator and the Merging Agent are integrated into the tool itself. All other agents are seperate programs: [DesiJ](https://github.com/hpiasg/desij), [ASGlogic](https://github.com/hpiasg/asglogic), and [breeze2stg](https://github.com/hpiasg/desij) are developed in-house ([[ASGtools|Home]]), while [PCOMP](http://homepages.cs.ncl.ac.uk/victor.khomenko/tools/tools.html), [Petrify](http://www.lsi.upc.edu/~jordicf/petrify/), [PUNF/MPSAT](http://homepages.cs.ncl.ac.uk/victor.khomenko/tools/tools.html), and [Synopsys Design Compiler](https://www.synopsys.com/) are third party tools. ASGresyn orchestrates all programs by calling them depending on the configuration and maintaining the generated data.

![ASGresyn architecture](https://raw.githubusercontent.com/wiki/hpiasg/asgtools/images/resyn.png)

### Links ###

[Repository](https://github.com/hpiasg/asgresyn)