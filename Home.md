# Misc Notes

## Setup

The dog1-lom VM on pig should be good to go -- try running the tests as shown by the README.

## Investigation (link dumping grounds)
* Where linux does its checks: https://elixir.bootlin.com/linux/v4.8.12/source/fs/namei.c#L468
* Strata's inode definition (at least one of them): https://github.com/williewillus/strata/blob/master/libfs/src/filesystem/shared.h#L199
* Strata permission checks (or lack thereof): https://github.com/williewillus/strata/blob/master/libfs/src/posix/posix_interface.c#L120