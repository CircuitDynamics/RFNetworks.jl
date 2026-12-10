# RFNetworks.jl

[![Docs](https://img.shields.io/badge/docs-dev-blue.svg)](https://circuitdynamics.github.io/RFNetworks.jl/dev/)

RFNetworks.jl is the sampled RF network layer of CircuitDynamics.jl. It provides frequency grids and the `Network` type, S/Z/Y/T conversions, renormalization and interpolation, connections (`cascade`, `connect`, `innerconnect`, `terminate`), ideal media, Touchstone 1.x files, noise networks and vector fitting with passivity enforcement. It depends only on Julia's standard libraries, and `using CircuitDynamics` re-exports its complete API.

## Development

RFNetworks.jl is developed in the [CircuitDynamics.jl](https://github.com/CircuitDynamics/CircuitDynamics.jl) repository, in [`lib/RFNetworks`](https://github.com/CircuitDynamics/CircuitDynamics.jl/tree/main/lib/RFNetworks). This repository is the package's public home and documentation site; it does not contain the package source.

Please open issues and pull requests in [CircuitDynamics.jl](https://github.com/CircuitDynamics/CircuitDynamics.jl): [issues](https://github.com/CircuitDynamics/CircuitDynamics.jl/issues), [pull requests](https://github.com/CircuitDynamics/CircuitDynamics.jl/pulls).

## Installation

Julia 1.11 or newer is required. The package (version 0.1) is not yet registered; install it from the CircuitDynamics.jl repository:

```julia
using Pkg
Pkg.add(url="https://github.com/CircuitDynamics/CircuitDynamics.jl", subdir="lib/RFNetworks")
```

## Usage

```julia
using RFNetworks

f = Frequency(0.1, 10, 201; unit=:GHz)
line = transmission_line(f, x -> 2pi * im * x / 3e8, 50, 0.03)
chain = cascade(attenuator(f, 3), line)
s2z(chain)                     # impedance parameters, ohms
group_delay(chain)             # seconds
model = vector_fit(chain; poles=8)
```

## Documentation

- [RFNetworks.jl documentation site](https://circuitdynamics.github.io/RFNetworks.jl/)
- [CircuitDynamics.jl manual](https://circuitdynamics.github.io/CircuitDynamics.jl/dev/), which contains the full API:
  - [RF networks and vector fitting](https://circuitdynamics.github.io/CircuitDynamics.jl/dev/rf-networks/)
  - [API reference: RF networks and linear blocks](https://circuitdynamics.github.io/CircuitDynamics.jl/dev/api/rf-networks/)

## License

BSD 3-Clause License, Copyright (c) 2026, CircuitDynamics.jl contributors. See [LICENSE](LICENSE).
