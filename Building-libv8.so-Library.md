The V8 runtime can be built as a standalone shared library, to be invoked by other products.

To do so, start by cloning the V8z code from GitHub:

	git clone https://github.com/andrewlow/v8z.git

### Header files

V8 header files which may be required by other products invoking the libv8.so APIs.  These header files are found in _v8z/include_.

### Building 31-bit libv8.so

Execute the following commands:

	cd v8z
	make dependencies
	make s390 -j4 library=shared

The 31-bit library will be found in _v8z/out/s390.release/lib.target/libv8.so_.

### Building 64-bit libv8.so

Execute the following commands:
	
	cd v8z
	make dependencies
	make s390x -j4  library=shared

The 64-bit library will be found in _v8z/out/s390x.release/lib.target/libv8.so_.
