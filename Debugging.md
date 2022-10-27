# Debugging overview

`oqsprovider` has various debugging capabilities built in that are not enabled by default. This page documents how to enable them.

## Background 

`oqsprovider` can be made to output extensive traces of its operation when built in "Debug" configuration.

## Setup

Run `cmake` with "-DCMAKE_BUILD_TYPE=Debug" set. See [fullbuild.sh](https://github.com/open-quantum-safe/oqs-provider/blob/2c23b955fe27d46b539da258cf997213c6f57698/scripts/fullbuild.sh#L31-L32) script for an example how/where to add this option.

## Environment variables

Debug output level can be controlled by (selectively) setting one or several of the following environment variables, e.g., via `export OQSPROV=1`.

* OQSPROV: General provider (registration) output
* OQSKM: Key management operations
* OQSKEY: Operations on key material
* OQSSIG: Signature operations
* OQSKEM: KEM operations
* OQSDEC: Decode operations
* OQSENC: Encode operations
