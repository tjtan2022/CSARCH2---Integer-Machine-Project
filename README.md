
# Integer Machine — CSARCH2 Simulation Project

A responsive, browser-based GUI for Machine 1: Integer Machine.

## Run locally
1. Download or clone this folder.
2. Open `index.html` in a modern browser (Chrome, Firefox, Safari, or Edge).
3. No package installation or backend is required.

## Features
- Decimal integer to unsigned and signed two's-complement binary conversion.
- Configurable widths from 2 to 64 bits and custom widths up to 4096 bits.
- Range validation for unsigned and signed representations.
- Sequential shift-and-add multiplier shown at register level (C, A, Q, M): add when Q0=1, then shift C,A,Q right, once per cycle.
- Non-restoring divider trace (shift left A:Q, add/subtract M, set Q0), including final remainder restoration.
- Widths above 64 bits compute every cycle but display only the first 8 and last 8 trace rows to keep the browser responsive.
- Decimal or binary operand entry, zero-divisor validation, and operand-width checks.
- Responsive dark interface with cyan, violet, and pink accents.

## Important implementation note
The multiplication and division circuit demonstrations use unsigned, non-negative operands. The conversion panel displays both unsigned and signed ranges and representations. Arithmetic output is shown as a 2n-bit product for multiplication and n-bit quotient/remainder for division.

## Test cases
The Google Sheet Link here: https://docs.google.com/spreadsheets/d/1a7C_hgQSV2fSuNTCxOWKmpPVDVNatqGnnEKIUIWnFB0/edit?usp=sharing contains test cases organized by Conversion, Multiplication, Division, and Boundary/Validation. 

