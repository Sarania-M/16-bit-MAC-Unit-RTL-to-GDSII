# 16-bit-MAC-Unit-RTL-to-GDSII 
Parameter	Specification
Design	16-bit MAC
Input A	16-bit signed
Input B	16-bit signed
Product	32-bit signed
Accumulator	32-bit
Clock	Positive-edge triggered
Reset	Active-high synchronous
Enable	Active-high
Reset value	0
Overflow	Wraparound (32-bit arithmetic)
Initial architecture	Non-pipelined
How the circuit should behave
We will establish these rules:
	When reset is high, the accumulator becomes zero at the next rising clock edge.
	When enable is high, the circuit calculates:
Y_new=Y_old+(A×B)
	When enable is low, the previous accumulated result is retained.
	Inputs are sampled at the rising clock edge.
	Arithmetic overflow wraps around within 32 bits.
