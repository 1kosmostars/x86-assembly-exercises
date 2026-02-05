# x86 Assembly Exercises Collection (TASM)

Solutions to educational tasks in x86 assembly programming using TASM (Turbo Assembler).

## 📋 Contents

The project contains solutions for 14 exercises demonstrating various assembly programming concepts:

### Exercises 1-4: Arrays and Loops Basics
- **ex1**: Fill array with characters from 'a' to 'm'
- **ex2**: Fill array with digit characters from '0' to '9'
- **ex3**: Fill array with numbers from 0 to 9
- **ex4**: Conditional array filling (odd addresses and addresses divisible by 7)

### Exercises 5-6: Buffer Operations
- **ex5**: Copy 10 bytes from one buffer to another
- **ex6**: Value filtering (copy only values > 12)

### Exercises 7a-7b: String Length Calculation
- **ex7a**: Calculate byte string length (until 0Dh character)
- **ex7b**: Calculate word string length (until 0DDDDh)

### Exercise 8: Arithmetic Operations
- **ex8**: Sum all numbers greater than 100 from array

### Exercise 9: Data Classification
- **ex9**: Count positive, negative, and zero values

### Exercise 10: Binary Representation
- **ex10**: Convert byte to binary string

### Exercise 11: Bitwise Operations
- **ex11**: Check if bits 7 and 8 are set

### Exercise 12: Range Validation
- **ex12**: Copy value if it's in range [10, 70]

### Exercise 13: String to Number Conversion
- **ex13**: Convert digit string to numeric value

### Exercises 14a-14c: Hexadecimal Representation
- **ex14a**: Convert 4 bits to hex character
- **ex14b**: Convert byte to two hex characters
- **ex14c**: Convert word to four hex characters

### Helper Procedures
- **ShowAxDecimal**: Display AX value in decimal format
- **printBytesAXTimes**: Print bytes to screen

## 🛠️ Requirements

- **TASM** (Turbo Assembler) or compatible assembler (MASM)
- **DOSBox** or other DOS emulator for execution
- Or real DOS/Windows environment with 16-bit application support

## 🚀 Compilation and Execution

### Using TASM

```bash
# Assembly
tasm /zi ikomTasm8086.asm

# Linking
tlink /v ikomTasm8086.obj

# Run
ikomTasm8086.exe
```

### Using MASM (alternative)

```bash
# Assembly
masm ikomTasm8086.asm;

# Linking
link ikomTasm8086.obj;

# Run
ikomTasm8086.exe
```

## 📝 Code Structure

The program uses the `small` memory model and the following segments:

- **DATASEG**: Contains all global variables and arrays
- **CODESEG**: Contains program code and procedures
- **STACK**: Stack segment with 256 bytes

## 🔧 Implementation Features

- All procedures save and restore used registers
- Public declarations for external visibility
- Proper DOS interrupt handling (INT 21h)
- Structured approach with labels and comments

## 📚 Concepts Used

- Register operations (AX, BX, CX, DX, SI, DI)
- Loops (LOOP, conditional jumps)
- DOS interrupts
- Bitwise operations (SHL, SHR, AND, TEST)
- Memory addressing
- Stack and procedures

## 👤 Author

Ivan Kosmynin

## 📄 License

This project is created for educational purposes.

## ⚠️ Note

This is a coursework assignment. The code is intended to demonstrate understanding of x86 assembly programming fundamentals.
