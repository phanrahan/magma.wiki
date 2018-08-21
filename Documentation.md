Documentation has moved to https://github.com/phanrahan/magma/tree/master/doc

# THE REST OF THIS PAGE IS OUT OF DATE

[Installation](https://github.com/phanrahan/magma/wiki)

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

- [Mantle](https://github.com/phanrahan/mantle)

[Circuits](https://github.com/phanrahan/magma/wiki/Circuits/)
- Circuits
- Circuit instances
- Wiring
- Naming conventions

[Circuit Metaprogramming](https://github.com/phanrahan/magma/wiki/Circuit-Metaprogramming/)
- Declarations: DeclareCircuit
- Definitions: DefineCircuit, EndCircuit
- class SubCircuit(Circuit)
- Verilog declatations: DeclareFromVerilog, DeclareFromVerilogFile
- Verilog definitions: DefineFromVerilog, DefineFromVerilogFile, DefineFromTemplatedVerilog, DefineFromTemplatedVerilogFile

[Higher-Order Circuit functions](https://github.com/phanrahan/magma/wiki/Higher-Order-Circuit-Operators/)
- compose
- curry, uncurry
- fork, join, flat
- fold, scan
- braid
- row, col, map_

Appendix: Running the Python Simulator

Appendix: Running on the icestick

Appendix: Logisym

