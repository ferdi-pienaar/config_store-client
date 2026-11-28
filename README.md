# Introduction
This project is an example client of [config_store](https://github.com/ferdi-pienaar/config_store).

# Building
To use libraries installed in non-standard location, configure like this:
```sh
cmake -S . -B build -DCMAKE_PREFIX_PATH=<install/path>
```
then build:
```sh
cmake --build build
```
# Running
The application can be run directly, or with the front end script that provides command completion and command history.

## Run without front end script
```sh
build/config_store_client cfg.tlv
```
- build/config_store_client is the executable
- cfg.tlv is the file that contains persistent configuration

## Run with front end script for command completion and history
To run with the front end script:
```sh
<install/path>/bin/config_store_front_end config/cfg.yaml build/config_store_client cfg.tlv
```
where
- `<install/path>` is the library installation location used during build (see [Building](#building) above)
- config/cfg.yaml is the descriptor that's also used to build the executable
- build/config_store_client is the executable
- cfg.tlv is the file that contains persistent configuration
