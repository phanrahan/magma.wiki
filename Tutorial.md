move to magmathon repo?

Installation

Getting started
- Creating circuits
- Generating verilog
- Running the simulator

Circuits
- Meta-programmed Circuits
- Circuits
- Circuit instances

Wiring
- wire
- call circuit instance

Combinational logic
- Logic operators
- Arithmetic operators
- Comparison operators

Sequential logic
- Flip flops: DFF, ...
- Registers

Types and operations
- Bit
- Array(n,T)
- Tuple(name0, T0, name1, T1, …, namen, Tn)
- Bits(n) = Array(n, Bit)
- SInt(n)
- UInt(n)

Circuit metaprograming
- Declarations: DeclareCircuit
- Definitions: DefineCircuit, EndCircuit
- DefineX convention
- DefineRegister(n)

Circuit subclasses
- class SubCircuit(Circuit)

Higher-order circuit operators
- compose
- curry, uncurry
- fork, join, flat
- row, col
- fold
- braid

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



