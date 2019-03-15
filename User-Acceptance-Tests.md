## Source code
* `Changelog` has been updated
* `README` is still up2date
* Docker image build (change repo for testing): `docker build docker`

## Installation
* Global installation works on Linux with nodejs 10: `sudo install -g openzim/mwoffliner`
* Version is printed properly: `mwoffliner --version` and `mwoffliner -v`
* Help is printed properly: `mwoffliner --help` and `mwoffliner -h` and `mwoffliner`

## Basic Wikipedia
* Simple bm.wikipedia.org dump: `mwoffliner --mwUrl=https://bm.wikipedia.org/ --adminEmail="kelson@kiwix.org" --verbose`
* Last `mwoffliner` execution was OK `echo $?` (`0` should be printed)
* ZIM file has been created properly: `zimdump -C out/wikipedia_bm_all_2019-03.zim` and `zimcheck out/wikipedia_bm_all_2019-03.zim`