Types, Operators, and Functions

## Type hierarchy

Magma is a strongly typed language within python.
The base type in Magma is a `Type`.

The first major set of types are single bit types. 
They are subclasses of `_Bit`.
```
class _Bit(Type)
  class Clock(_Bit)
  class Bit(_Bit)
```
The `Bit` type can be used in logical operations;
the `Clock type can only be wired to other clocks.

The second major type in Magma is the `Array` type.
An `Array` consists of `n` values of the same type `T`.
```
Array(n,T)
  Bits(n) # = Array(n, Bit)
    SInt(n)
    UInt(n)
```
These type constructors are functions in python.
When calling these functions they return a a new class of that type.
The `Bits` types is equivalent to an array of `Bit`.
The `UInt` and `SInt` created unsigned and signed integer types.
`Bits`, `UInt`, and `SInt` are separate types because support different operations.

The third major type in Magma is the `Tuple` type.
An `Tuple` consists of `n` named values of different types `Tn`.
```
Tuple(name0, T0, name1, T1, …, namen, Tn)
```
This type constructor is also a python function and returns a new Magma `Type`.

Magma types are python classes.
The Magma type `Type` is a subclass of `Kind`.
Types can be tested for equality and inequality.

## Conversions

The following conversion functions are provided.
```
# convert to a Bit
bit(int|clock|Array(1,Bit)|Bits(1)|UInt(1)|SInt(1))

# convert to a Clock
clock(int|bit|Array(1,Bit)|Bits(1)|UInt(1)|SInt(1))

# convert to an Array(n,T)
array(int|bit|Bits(n)|UInt(n)|SInt(n)|[t0, t1, ..., tn])

# convert to Bits(n)
bits(int|bit|Array(n,Bit)|UInt(n)|SInt(n)|[b0, b1, ..., bn])

# convert to an unsigned int UInt(n)
uint(int|bit|Array(n,Bit)|Bits(n)|SInt(n)|[t0, b1, ..., bn])

# convert to a signed int SInt(n)
  - sint(int|bit|Array(n,Bit)|Bits(n)|UInt(n)|[t0, b1, ..., bn])
```

## Operations

All types support the following operators:
- Equal `==`
- Not Equal `!=`

The `Bit` type supports the following logical operators.
- And `&` 
- Or `|` 
- Exclusive or `^` 
- Not `~`

The `Bits` type supports the following logical operators.
- And `&` 
- Or `|` 
- Exclusive or `^` 
- Not `~`
- Logical right shift (with zeros) `>>` 
- Logical left shift (with zeros) `<<`

The `UInt` and `SInt` types support all the logical operators
as well as arithmetic and comparison operastors.
- Add `+`
- Subtract `-`
- Multiply `*`
- Divide `/`
- Less than `<`
- Less than or equal `<=`
- Greater than `>`
- Greater than or equal `>=`
Note that the the right shift operator when applied to an `SInt` becomes 
an arithmetic shift right (which replicates the sign bit as it shifts right).

## Functions

Magma has many other utility functions.

```
# concatenate Arrays, Bits, UInt, SInt.
concat(a0, a1, ...,an)

# form an array by repeat a complex value n times
# form an Bits by repeating a bit n times.
repeat(value, n)

# zero extend a Bits, UInt, SInt by n bits
zext(bits, n)

# sign extend a SInt by n bits
sext(sint, n)
```