# RFNetworks.jl

RFNetworks.jl is the sampled RF network layer of CircuitDynamics.jl. It provides frequency grids and the `Network` type, S/Z/Y/T conversions, renormalization and interpolation, connections (`cascade`, `connect`, `innerconnect`, `terminate`), ideal media, Touchstone 1.x files, noise networks and vector fitting with passivity enforcement. It depends only on Julia's standard libraries, and `using CircuitDynamics` re-exports its complete API.

## Installation

Julia 1.11 or newer is required. Version 0.1 is not yet registered; install it from the CircuitDynamics.jl repository:

```julia
using Pkg
Pkg.add(url="https://github.com/CircuitDynamics/CircuitDynamics.jl", subdir="lib/RFNetworks")
```

## Example

```julia
using RFNetworks

f = Frequency(0.1, 10, 201; unit=:GHz)
line = transmission_line(f, x -> 2pi * im * x / 3e8, 50, 0.03)
chain = cascade(attenuator(f, 3), line)
s2z(chain)                     # impedance parameters, ohms
group_delay(chain)             # seconds
model = vector_fit(chain; poles=8)
```

## Source and development

The source is in [`lib/RFNetworks`](https://github.com/CircuitDynamics/CircuitDynamics.jl/tree/main/lib/RFNetworks) of the [CircuitDynamics.jl](https://github.com/CircuitDynamics/CircuitDynamics.jl) repository. Issues and pull requests go to [CircuitDynamics.jl](https://github.com/CircuitDynamics/CircuitDynamics.jl/issues).

## Documentation

The full API is documented in the [CircuitDynamics.jl manual](https://circuitdynamics.github.io/CircuitDynamics.jl/dev/):

- [RF networks and vector fitting](https://circuitdynamics.github.io/CircuitDynamics.jl/dev/rf-networks/)
- [API reference: RF networks and linear blocks](https://circuitdynamics.github.io/CircuitDynamics.jl/dev/api/rf-networks/)

## License

BSD 3-Clause License, Copyright (c) 2026, CircuitDynamics.jl contributors.
