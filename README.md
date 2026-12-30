# Image Steganography using LSB Encoding and Decoding

## Overview
This project implements Image Steganography using the Least Significant Bit (LSB) technique in C. It hides secret text data inside a BMP image and retrieves the hidden information through decoding.

## Features
- Encode secret text into a BMP image.
- Decode hidden text from a stego image.
- Uses LSB manipulation for data hiding.
- Supports command-line arguments.

## Technologies Used
- Embedded C
- File Handling
- Bitwise Operations
- Pointers
- Structures
- Command-Line Arguments

## Compilation
gcc -Wall -Wextra *.c -o steganography

## Execution

**Encoding:**
./steganography -e secret.txt beautiful.bmp stego.bmp

**Decoding:**
./steganography -d stego.bmp


## Author
Shravani Gurav
