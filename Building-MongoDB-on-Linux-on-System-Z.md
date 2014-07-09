To build MongoDB on Linux on System Z:

1. Get 31-bit / 64-bit libv8.so, and install them into the normal system locations, usually under /usr/lib or /usr/lib64.  Follow the instructions here to build the library: [Building libv8.so library](https://github.com/andrewlow/v8z/wiki/Building-libv8.so-Library)

2. Clone the latest MongoDB fork from PPC, which includes changes for big-endian platforms.  As of July 9, 2014, we recommend you get the branch r2.4.9-ppc, as the 2.6.1 branch has not been made big-endian aware.

		git clone https://github.com/ibmsoe/mongo
		git fetch
		git checkout -b r2.4.9-ppc remotes/origin/r2.4.9-ppc

3. To build MongoDB


