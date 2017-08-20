move to magmathon repo?

Installation

[Getting Started](https://github.com/phanrahan/magma/wiki/Getting-Started/)

[Circuits](https://github.com/phanrahan/magma/wiki/Circuits/)
- Meta-programmed Circuits
- Circuits
- Circuit instances

[Wiring](https://github.com/phanrahan/magma/wiki/Wiring/)
Wiring
- wire
- call circuit instance

[Combinational Logic](https://github.com/phanrahan/magma/wiki/Combinational/)
Combinational logic
- Logic operators
- Arithmetic operators
- Comparison operators

[Sequential Logic](https://github.com/phanrahan/magma/wiki/Sequential/)
Sequential logic
- Flip flops: DFF, ...
- Registers

[Types](https://github.com/phanrahan/magma/wiki/Types/)

[Circuit Metaprogramming](https://github.com/phanrahan/magma/wiki/Metaprogramming/)
Circuit metaprograming
- Declarations: DeclareCircuit
- Definitions: DefineCircuit, EndCircuit
- DefineX convention
- DefineRegister(n)

[Circuit Subclasses](https://github.com/phanrahan/magma/wiki/Subclass/)
Circuit subclasses
- class SubCircuit(Circuit)

[Higher-Order circuit operators](https://github.com/phanrahan/magma/wiki/Higher/)

Appendix: Logisym
- generating magma circuit from logisim

Appendix: Python Simulator

Appendix: Running on the icestick

Appendix: Naming conventions

o review naming conventions

    # DefineX - create circuit X, by convention Circuits are capitalized
    Mux = DefineMux(height, width)
    - arguments to DefineMux are metaprogram parameters

    # Capitalized names indicate Circuits - create an instance of a Circuit
    mux2 = Mux2()
    mux4 = Mux4()
    mux8 = Mux8()
    mux16 = Mux16()
    
    # arguments to Circuit constructors are instance arguments
    lut4 = LUT2([0,1,0,1])

    mux = Mux(height, width) - instance a mux of that height and width
    - calls DefineMux under the hood?
    - these aren't instance arguments - no consistent with the conventions

    # Lowercase names are circuit instances
    mux(S, I0, I1) - wire up arguments to the inputs, return the outputs

    # library functions that create a circuit instance based on the type of the inputs
    mux(S, I0, I1) - instance a mux and wire it up

    Other examples
    And2 = DefineAnd(2)
    Add2 = DefineAdd(2)



