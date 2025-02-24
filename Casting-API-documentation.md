# Events

## `mishap`
- `string` the events name ("mishap")
- `string` the attachment name (eg: "back")
- `string` the mishap (eg: "MishapInvalidIota")
- `string` the mishap (eg: "Expected X got Y")
- `string` the pattern that caused the mishap (eg: "Hermes Gambit")

## `reveal`
- `string` the events name ("reveal")
- `string` the attachment name (eg: "back")
- `string` the contents of the reveal (eg: "HexPattern[SOUTH_EAST, deaqq]")

# Functions

## `getStack`
`getStack() -> [Iota]`
returns the entire stack of the peripheral as a list

## `pushStack`
`pushStack(Iota)`
pushes a iota to the top of the stack

## `popStack`
`popStack() -> Iota`
pops one iota off the top of the stack.

## `clearStack`
`clearStack() -> number`
returns the number of iotas deleted off of the stack

## `setStack`
`setStack([Iota])`
sets the stacak of the peripheral.

## `enlightened`
`enlightened() -> bool`
returns true if this turtle can cast great spells

## `getRavenmind`
`getRavenmind() -> Iota`
gets the ravenmind of this peripheral

## `setRavenmind`
`setRavenmind(Iota)`
sets the ravenmind of this peripheral

## `runPattern`
`runPattern()` or `runPattern(Iota)` or `runPattern(string, string)`
- `runPattern()` instantly executes hermes gambit.
- `runPattern(Iota)` instantly deserializes and executes the given iota
- `runPattern(string,string)` is for anglesig, direction eg: `runPattern("NORTH_EAST", "qqawq")`