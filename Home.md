# Misc Notes

## Setup

Quote of tim:

Those of you have sent me your public key should be able to access the
machine now. You'll first need to ssh to pig with an account I've set
up for you:

ssh strata_access@pig.csres.utexas.edu

Then, you can get to the machine via
ssh dog1-lom

The password is just ... for now, you should probably change
it. One other thing to note is that if you're setting up Strata with
the github instructions (https://github.com/ut-osa/strata), you don't
need to compile a kernel or setup pmem devices, I've already done that
for you. You'll need to do step 1 of building Strata (the device sizes
are 4G and 2G for 0.0 and 1.0), but not step 2. Then, you can also
skip step 1 of running Strata.

The dog1-lom VM on pig should be good to go -- try running the tests as shown by the README.

## Investigation (link dumping grounds)
* Where linux does its checks: https://elixir.bootlin.com/linux/v4.8.12/source/fs/namei.c#L468
* Strata's inode definition (at least one of them): https://github.com/williewillus/strata/blob/master/libfs/src/filesystem/shared.h#L199
* Strata permission checks (or lack thereof): https://github.com/williewillus/strata/blob/master/libfs/src/posix/posix_interface.c#L120

Symbolic Links in Linux:
"On Linux, the permissions of a symbolic link are not used in any
       operations; the permissions are always 0777 (read, write, and execute
       for all user categories), and can't be changed" (from Man page)