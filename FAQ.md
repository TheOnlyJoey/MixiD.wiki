# Q: Why does the audio interface disappear when using MixiD

A:
This is intended behavior.
By default, the audio interface is claimed by the Linux kernel exclusively, so in order to change any data on the interface, we have to temporarily disconnect it from the kernel, claim it exclusively, do the edits we want to do, and then give it back on Disconnect or closing the application.
We recommend that you use MixiD just when making changes, and close it out whenever you want to resume regular operations.

# Q: How about the EVO line?

A:
Currently we are focusing on feature parity (and possibly beyond) for the iD interfaces. The EVO protocol and feature-set is a bit different, and requires dedicated work and some rewrites to implement. We are looking into supporting the EVO interfaces, and pull requests are always welcome!