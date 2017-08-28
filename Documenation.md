move to magmathon repo?

[Installation[(https://github.com/phanrahan/magma/wiki)

[Getting Started](https://github.com/phanrahan/magma/wiki/Getting-Started/)
- [Full Adder](https://github.com/phanrahan/magma/blob/master/notebooks/tutorial/FullAdder.ipynb)
- [TFF](https://github.com/phanrahan/magma/blob/master/notebooks/tutorial/TFF.ipynb)
- [Counter](https://github.com/phanrahan/magma/blob/master/notebooks/tutorial/Counter.ipynb)
- [Verilog](https://github.com/phanrahan/magma/blob/master/notebooks/tutorial/Verilog.ipynb)

[Types, Operators, and Functions](https://github.com/phanrahan/magma/wiki/Types,-Operators,-and-Functions)
- Type hierarchy
  - Clock
  - Bit
  - Array(n,T)
    - Bits(n) = Array(n, Bit)
      - SInt(n)
      - UInt(n)
  - Tuple(name0, T0, name1, T1, …, namen, Tn)

- Operators
   - All
     - \== \!=
  - Bit
     - & | ^ ~
  - Bits
     - & | ^ ~ >> <<
  - UInt, Sint
     - \>>
     - +, -, *, /
     - < <= > >=

- Functions
  - concat
  - repeat
  - zext
  - sext

[Circuits](https://github.com/phanrahan/magma/wiki/Circuits/)

- Combinational logic
  - Logical Operators
  - Arithmetic Operators
  - Comparison Operators
  - Multiplexers
  - Decoders, Encoders, and Arbiters
- Sequential logic
  - Flip-flops and Register
  - Counters
  - Shift Registers
- Memory

[Circuit Metaprogramming](https://github.com/phanrahan/magma/wiki/Circuit-Metaprogramming/)
- Declarations: DeclareCircuit
- Definitions: DefineCircuit, EndCircuit
- class SubCircuit(Circuit)

[Higher-Order Circuit functions](https://github.com/phanrahan/magma/wiki/Higher-Order-Circuit-Operators/)
- compose
- curry, uncurry
- fork, join, flat
- fold, scan
- braid
- row, col, map_

Appendix: Python Simulator

Appendix: Running on the icestick

Appendix: Logisym

[Appendix: Naming conventions](https://github.com/phanrahan/magma/wiki/Naming/)
