## Circuits and Circuit Instances

The most important class in Magma is the `Circuit` class. 
Circuits roughly correspond to verilog modules.
Circuit instances represent physically realized functional units in hardware.

As an example,
```
class Mux2(Circuit)
```
represents a basic multiplexer.
By convention, circuit classes are capitalized.

Instancing `Mux2` creates an instance of a multiplexer.
```
mux2 = Mux2()
```
By convention, circuit instances are named using lower-case.

Often particular circuit classes exist in many differenet
parameterized forms.
Different circuits of that form can be created using a circuit generator.
```
Mux2x8 = DefineMux(2,8)
```
The function `DefineMux` has two arguments,
the height and the width.
It creates a new circuit class Mux2x8.
But convention, circuit generators begin with the name `Define`.

Circuit instances can then be created using the circuit class.
```
mux2x8 = Mux2x8()
```

Magma provides many different ways to create circuit instances.
For example,
```
mux2x8 = Mux(2,8) # equivalent to DefineMux(2,8)()
```
will create a circuit Mux2x8 and then return an instance of that circuit.
The function `Mux` takes the same arguments as `DefineMux`.

It is also possible to create a circuit instance and wire it up immediately.
Assuming `I0:Bits(8)`, `I1:(Bits(8)`, and `S:Bit`,
the following
```
O = mux(I0, I1, S) # equivalent to Mux(2, len(I0))(I0, I1, S)
```

## Mantle Primitives

Magma has built-in operators for combinational logic functions
including logical operators, arithmetic operators, and comparison operators.
It also builds in basic multiplexers.
Finally, registers and memories are defined as primitive circuits.

Additional circuits are provided in the
[Mantle](https://github.com/phanrahan/mantle) library.
These circuits include counters, shift register, and other useful functions.
Finally, the mantle library include low-level device primitives for different FPGAs,
and efficient vendor-specific implementations of the standard Magma primitives.

- Combinational logic
  - [Logical Operators](https://github.com/phanrahan/mantle/blob/master/doc/logic.md)
  - [Arithmetic Operators](https://github.com/phanrahan/mantle/blob/master/doc/arith.md)
  - [Comparison Operators](https://github.com/phanrahan/mantle/blob/master/doc/compare.md)
  - [Multiplexers](https://github.com/phanrahan/mantle/blob/master/doc/mux.md)
  - [Decoders, Encoders, and Arbiters](https://github.com/phanrahan/mantle/blob/master/doc/decode.md)
- Sequential logic
  - [Flip-flops and Register](https://github.com/phanrahan/mantle/blob/master/doc/register.md)
  - [Counters](https://github.com/phanrahan/mantle/blob/master/doc/counter.md)
  - [Shift Registers](https://github.com/phanrahan/mantle/blob/master/doc/shift.md)
- [Memory](https://github.com/phanrahan/mantle/blob/master/doc/memory.md)

