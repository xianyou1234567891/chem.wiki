First of all, this chem is not chemistry.

Welcome to Chem Wiki
---

<big>**Chem Language v3.0 Documentation**</big>

<big>**Language Overview**</big>

Chem is a statically typed programming language that blends assembly-level low-level control with high-level abstraction features.
Primarily imperative, with some declarative elements.

Name origin: Chem comes from the surname "Chen", and has no chemical meaning.

Design principles:

Low-level control: direct CPU register manipulation
Static typing: types determined at compile time; booleans t/f automatically convert to 1/0 or empty strings
Minimal control: only jmp, if, and loop structures provided
Explicit management: variable sizes are calculated in bits

<big>**Type System**</big>

num       - Signed integer, 1–64 bits
bool      - Boolean, 1–8 bits
byte      - Unsigned byte, fixed 8 bits
char      - Character, 8–32 bits
prt       - Pointer, architecture-dependent
arr       - Array, element size × count

<big>**Keywords**</big>

if      Conditional branch
loop    Loop
jmp     Unconditional jump
func    Pure function (no side effects)
sys     System function (allows side effects)
give    Return value
macro   Macro
class   Class
member  Member
push    Push to stack
pop     Pop from stack
sysout  Output
sysin   Input
sysexit Halt
excuse  Embed foreign code
end     End embedding

<big>**Operators**</big>

A + B    Addition
A - B    Subtraction
A * B    Multiplication
A / B    Division
- A      Negation
A ++     Increment
A --     Decrement
A & B    Bitwise AND
A | B    Bitwise OR
! A      Bitwise NOT
A >> B   Right shift
A << B   Left shift
A = B    Assignment
A == B   Comparison (stores result in target as t/f)
A != B   Comparison (stores result in target as t/f)
A > B    Comparison (stores result in target as t/f)
A >= B   Comparison (stores result in target as t/f)
A < B    Comparison (stores result in target as t/f)
A <= B   Comparison (stores result in target as t/f)

<big>**Type Conversions**</big>

num → bool : 0 → f, non-zero → t
bool → num : t → 1, f → 0
bool → char: t → "1", f → ""
char → num : ASCII code value
prt ↔ num  : address ↔ numeric value

<big>**Variable Declaration**</big>

type size name value;    // Create variable, size is mandatory
type size name;          // Create variable, uninitialized

Important: The `=` symbol cannot be used in declarations; it is only used for assignment.

<big>**Labels**</big>

label_name:    // Used for jmp jumps

<big>**Control Structures**</big>

Unconditional jump:

jmp label_name;

Conditional branch:

if condition {
    body;
}

Loop:

loop {
    body;    // Use jmp to exit
}

<big>**Functions**</big>

Pure function (no side effects):

func function_name(parameter_list) {
    body;    // No global modifications, no system calls allowed
    give return_value;
}

System function (allows side effects):

sys function_name(parameter_list) {
    body;    // Allows global modifications and system calls
}

Function call:

type size name function(parameters);    // Call on creation
name = function(parameters);            // Call on existing variable
function(parameters);                   // Call as placeholder

<big>**System Calls**</big>

sysout(content);    // Output to console
sysin(variable);    // Input from console
sysexit;            // Halt

Register call:

rax = 12;
rdi = 0;
sys;    // Trigger system call

All general-purpose registers are supported; rip is read-only.

<big>**Pointers and Addresses**</big>

&variable        // Take address of variable
pointer to variable;  // Transfer value at pointer to variable

<big>**Arrays**</big>

Declaration:

arr element_size[element_count] name value;    // value optional

Access:

array_name[index]

Implicit conversion: array name can be converted to a pointer to its first element.

<big>**Stack Operations**</big>

push value;    // Push onto stack
pop variable;  // Pop top of stack into variable

<big>**Macros**</big>

%macro macro_name min_args-max_args {
    body;    // Parameters are %n, e.g. %1, %2
}

Argument range examples:
2-2 : exactly 2 arguments
1-3 : 1 to 3 arguments
0-* : any number of arguments

<big>**Classes and Objects**</big>

Class definition:

class class_name {
    member {
        type size property_name;
    }
    func method_name(parameters) {
        body;
        give return_value;
    }
}

Object creation:

class_name memory_size name value;    // memory_size optional, auto-calculated by compiler

Method call:

variable.method(parameters);

Inheritance (copy from parent):

Child class automatically copies all members and methods from parent:

class child_class parent_class {
    // new members and methods
}

<big>**Scopes**</big>

{
    scope;    // internal variables are local
}

<big>**Excuse Mechanism**</big>

excuse target_language {
    embedded_code;
}
end;

Supported languages:
Languages with an installed compiler.

The target language compiler must be installed. Embedded code cannot directly interact with Chem variables.

<big>**Syntax Conventions**</big>

1.
Chem mode prohibits indentation; all code must be left-aligned.

2.
Statements end with a semicolon.

3.
Comments use // for single-line, /* */ for multi-line.

4.
Sizes are in bits, not bytes.

5.
Boolean t/f auto-conversion:
target is num : t → 1, f → 0
target is char: t → "1", f → ""
target is byte: t → 1, f → 0

<big>**Hem Extension**</big>

Hem extends Chem with:

1.
Indentation allowed

2.
toget {
    concurrent code;
}
Parallel execution

3.
Automatic memory management (garbage collection)

4.
New types: str, set, list, dict

5.
#include header_file;

6.
in operator (member check)

7.
Composite standard library save.hem

<big>**Zhem Integration**</big>

Integrates Chem and Hem:

low {
    // Chem code
}
high {
    // Hem code
}

low blocks use Chem syntax, high blocks use Hem syntax, data shared via global variables.

<big>**Standard Library**</big>

Built-in: sysout, sysin, sys, sysexit

Standard library files:
save.chem: Chem base library
save.hem: Hem composite library (str, set, list, dict operations)

<big>**Compilation and Execution**</big>

Process: source file → lexical analysis → syntax analysis → type checking → code generation → assembly / machine code

Compile command: chemc source.chem -o output

Registers: general-purpose registers are read/write; rip is read-only.

<big>**Error Handling**</big>

Compile-time errors:
Type mismatch
Undeclared identifier
Syntax error
Invalid size declaration

Runtime errors:
Division by zero
Null pointer access
Array out of bounds
Stack overflow

Recommendation: Enable bounds checking during development, disable for release.

2026.8.9

---

Discussions: Click to join Chem design discussions
(https://github.com/xianyou1234567891/chem/discussions)

---

Chem Language Mascot (Duomi):
<img width="400" style="max-width: 100%; height: auto;" src="https://github.com/user-attachments/assets/24454b7c-93dc-49f2-b8d2-e474b1c0dc75" />
---