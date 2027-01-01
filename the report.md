# HARDWARE-DIGITAL

## 1. 4 bit adder using basic gates

Built using the logical expression for a **full adder:-**

**SUM**=A **XOR** B **XOR** C

**COUT**=AB + C(A XOR B)

to get 4 bit give COUT of previous full adder as Cin to next adder

The 4 bit full adder is built using only **NAND** gates and two 4 bit input and one 4 bit output.
To understand input and output LEDs are given.

### 5 test cases:

#### 1. BOTH inputs 0000 :

<img width="1310" height="525" alt="image" src="https://github.com/user-attachments/assets/578cb447-ef01-43c1-85f0-005691a223e2" />

**sum**=0000
**cout**=0

#### 2. 0010 and 0011:

<img width="1325" height="471" alt="Screenshot 2027-01-01 102131" src="https://github.com/user-attachments/assets/a9e1f33d-a986-4a24-8f14-3c0ef2640fe1" />

**sum**=0101
**cout**=0

#### 3. 0101 and 0110:

<img width="1353" height="460" alt="image" src="https://github.com/user-attachments/assets/db02fc13-0d0f-4e07-b1c0-be0f90899afc" />

**sum**=1011
**cout**=0

#### 4. 1111 and 0001: (OVERFLOW CONDITION)

<img width="1328" height="458" alt="image" src="https://github.com/user-attachments/assets/2bb709e6-a4a9-4217-a6a6-3629c9e34bd1" />

**sum**=0000
**cout**=1

#### 5. 1111 and 1111: (OVERFLOW CONDITION)

<img width="1358" height="485" alt="image" src="https://github.com/user-attachments/assets/bcfb2a81-7c1e-4e13-b044-d987e00653b8" />

**sum**=1110
**cout**=1
