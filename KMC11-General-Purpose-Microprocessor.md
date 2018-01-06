The KMC11 is a communications co-processor that is used to off-load DUP11 data movement tasks from the KS10 to the KMC11.

The KS10 supports only a single KMC11; however, a single KMC11 can manage several DUP11 Synchronous Serial Interfaces.

The KMC11 Verilog implementation is fully parameterized: the base IO address and the interrupt vector are controlled by module parameters. 

The KMC11 configuration is illustrated below:

