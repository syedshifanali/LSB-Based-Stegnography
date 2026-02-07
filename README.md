# LSB-Based Image Steganography (C)

## Overview
This project implements Least Significant Bit (LSB) based steganography using the C programming language. It hides secret data inside a BMP image by modifying the least significant bits of pixel values, ensuring minimal visual distortion. The hidden data can be securely extracted using a decoding process.

The project focuses on low-level data manipulation, bitwise operations, and file handling, making it suitable for system-level and embedded software roles.

## Features
- Encode secret data into BMP images
- Decode hidden data from stego images
- Magic string validation for authentication
- Supports text and binary secret files
- Minimal image quality loss
- Error handling and format validation

## Technologies Used
- Language: C
- Concepts:
  - Bitwise operations
  - File handling
  - Structures and pointers
  - Dynamic memory allocation
  - Modular programming

## Project Flow

### Encoding
1. Read and validate the input BMP image.
2. Check image capacity for secret data.
3. Copy BMP header to output image.
4. Embed / getting your own magic string.
5. Embed secret file size and extension.
6. Embed secret file data using LSB technique.
7. Generate stego image.

### Decoding
1. Read and validate the stego image.
2. Extract and verify magic string.
3. Extract secret file size and extension.
4. Extract hidden data from LSBs.
5. Reconstruct the original secret file.

## Usage

### Compilation
gcc *.c -o stego

### Encoding
./stego -e input.bmp secret.txt output.bmp

### Decoding
./stego -d output.bmp

## Project Structure
LSB-Steganography/
│
├── encode.c
├── decode.c
├── common.c
├── types.h
├── main.c
├── input.bmp
├── secret.txt
└── README.md

## Limitations
- Supports only BMP image format
- Limited by image size
- No encryption (steganography only)

## Future Enhancements
- Add encryption before embedding
- Support PNG and JPEG formats
- GUI-based interface
- Improve capacity calculation

## Learning Outcomes
- Understanding of LSB steganography
- Hands-on experience with bit-level operations
- Improved file handling and memory management skills
- Practical exposure to information security concepts

## Author
Syed Shifan Ali
