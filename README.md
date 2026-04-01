This project implements a digital Steganography system using MATLAB. It focuses on hiding a text message (Watermark) inside a digital image without affecting its visual appearance. This is achieved by manipulating the Least Significant Bit (LSB) of the pixels.

How it Works
The system follows a precise technical workflow:

Bit Conversion: The input text is converted into an 8-bit binary format.

Channel Extraction: The program isolates the Red Channel of the RGB image for data embedding.

LSB Embedding: Each bit of the binary watermark is hidden within the least significant bit of the image pixels using the bitset function.

Extraction: The hidden data is retrieved by reading the LSBs using the bitget function and reconstructing the original characters.

Key Technical Features
Invisible Watermarking: The changes in pixel values are so minimal that they are undetectable by the human eye.

Bit-Level Manipulation: Demonstrates advanced use of bitwise operations in MATLAB.

Data Integrity: Includes logic to ensure 100% accuracy during the extraction phase.
