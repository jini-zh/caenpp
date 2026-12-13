# caen++

C++ bindings for the CAEN libraries used to control VME modules and digitizers.

caen++ wraps the C APIs of CAENVMELib, CAENComm and (optionally) CAENDigitizer
in C++ classes: connections are described by a single `caen::Connection`
structure, errors are reported by exceptions, devices are closed automatically,
and module registers and data packets are exposed as typed fields instead of raw
bit masks. It also provides `caen-rw`, a command line tool to read and write
module registers.

The library was written for the data acquisition systems of the
[BUTTON](https://arxiv.org/abs/2510.13173) and WCTE experiments, and it
supports the hardware used there. Other modules can be added by deriving from
`caen::Device`.

## Supported hardware

| Class             | Hardware                                                 |
|-------------------|----------------------------------------------------------|
| `caen::Bridge`    | VME bridges V1718, V2718, V3718, V4718: VME cycles, pulsers, scalers, front panel I/O |
| `caen::Device`    | Generic register access to a VME module through CAENComm |
| `caen::V792`      | V792 32-channel QDC (V792A and V792N)                    |
| `caen::V1290`     | V1290 multihit TDC                                       |
| `caen::V1495`     | V1495 general purpose VME board                          |
| `caen::V6534`     | V6534 high voltage power supply                          |
| `caen::V812`      | V812 constant fraction discriminator                     |
| `caen::Digitizer` | Digitizers supported by CAENDigitizer, including DPP firmware |

Modules can be reached directly through a bridge (USB or Ethernet) or through
an optical CONET link (A2818, A3818, A4818, and A5818 with CAENVMELib 4.0 or
newer).

## Requirements

- Linux, a C++17 compiler (GCC by default) and bash
- [CAENVMELib](https://www.caen.it/products/caenvmelib-library/) and
  [CAENComm](https://www.caen.it/products/caencomm-library/)
- [CAENDigitizer](https://www.caen.it/products/caendigitizer-library/)
  (optional, needed for `caen::Digitizer`)

## Building and installing

```sh
./configure --prefix=/usr/local   # see ./configure --help
make
make install
```

`configure` detects CAENDigitizer automatically; use `--without-digitizer` to
build without it. The headers are installed into `<prefix>/include/caen++`, and
a pkg-config file `caen++.pc` is provided.

## Example

_Note: At the time of writing this I no longer have access to the hardware and
cannot test the code._

Read an event from a V792 QDC connected through a V1718 USB bridge:

```cpp
#include <iostream>

#include <caen++/v792.hpp>

int main() {
  caen::V792 qdc({
    .bridge  = caen::Connection::Bridge::V1718,
    .link    = 0,     // USB device number
    .address = 0x2000 // VME address set by the rotary switches
  }); // throws on failure

  caen::V792::Buffer buffer;
  qdc.readout(buffer);
  for (auto packet : buffer)
    if (packet.type() == caen::V792::Packet::Data) {
      auto data = packet.data();
      std::cout << int(data.channel()) << ' ' << data.value() << '\n';
    };
}
```

Compile with

```sh
g++ -std=c++20 example.cpp $(pkg-config --cflags --libs caen++)
```

`caen::Connection` is designed to be used with C++20 designated initializers,
which work like named parameters: only the fields relevant to the connection
need to be given. The library itself requires only C++17; in C++17 code, set
the fields one by one instead:

```cpp
caen::Connection connection;
connection.bridge  = caen::Connection::Bridge::V1718;
connection.link    = 0;
connection.address = 0x2000;

caen::V792 qdc(connection);
```

## caen-rw

`caen-rw` reads and writes registers of a VME module. Each input line contains a
hexadecimal register address, optionally followed by a value to write:

```sh
# read register 0x1000 of the module at VME address 0x2000 behind a V1718 bridge
echo 1000 | caen-rw --bridge V1718 --address 2000
```

Run `caen-rw --help` for the full list of options. Connection parameters can
also be given through the environment variables `CAENPP_BRIDGE`,
`CAENPP_ADDRESS`, etc.

## Status

caen++ was used in the BUTTON and WCTE DAQ but has no separate documentation
yet: the interface is described in comments in the headers, method names mostly
follow function names in CAEN C libraries, and register names follow the CAEN
manuals of the corresponding modules. Bug reports and contributions are
welcome.
