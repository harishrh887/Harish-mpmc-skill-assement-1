.Write an assembly language program in 8051 to search for a given number in an array of N elements and display whether the number is found or not found.

## AIM
To .Write an assembly language program in 8051 to search for a given number in an array of N elements and display whether the number is found or not found.

---

## APPARATUS REQUIRED
- Personal computer with dosbox software

---

## ALGORITHM
1 Start the program.

2 Initialize pointers and constants:

Load the starting address of the array into register R0.

Load the number of elements (N) into register R1.

Load the target value (number to be searched) into the accumulator (A).

3 Start the search loop:

Move the current array element (@R0) into register B.

Compare the value in A (TARGET) with the value in B (current element):

If equal, go to the label FOUND.

If not equal, go to the next step.

4 Increment the pointer:

Increment R0 to point to the next element in the array.

Decrement R1 (since one element has been checked).

If R1 ≠ 0, repeat the search loop (SEARCH_LOOP).

If R1 = 0, all elements have been checked — go to NOT_FOUND.

5 If the number is found:

Move 0FFH into Port 1 → MOV P1, #0FFH
(turns ON all LEDs or indicates “FOUND” status).

Jump to END_PROGRAM.

6 If the number is not found:

Move 00H into Port 1 → MOV P1, #00H
(turns OFF all LEDs or indicates “NOT FOUND”).

7 Jump to END_PROGRAM.

8 Stop execution:

The program stays at END_PROGRAM indefinitely.


---

## PROGRAM
```asm
ORG 0000H
 ARRAY:  DB 25H, 12H, 45H, 78H, 56H, 9AH, 3CH, 5EH  
N       EQU 08H                                    
TARGET  EQU 30H                                  
MAIN:
        MOV  R0, #ARRAY       
        MOV  R1, #N           
        MOV  A, #TARGET
 SEARCH_LOOP:
        MOV  B, @R0           
        CJNE A, B, NEXT       
        SJMP FOUND            
        INC  R0               
        DJNZ R1, SEARCH_LOOP
		NOT_FOUND:
        MOV  P1, #00H        
        SJMP END_PROGRAM     
FOUND:
        MOV  P1, #0FFH      
END_PROGRAM:
        SJMP END_PROGRAM
		
END

```
OUTPUT
![WhatsApp Image 2025-10-27 at 22 31 19_847955f9](https://github.com/user-attachments/assets/e7e6a64f-8d75-4eb7-8b41-2e923687e2bf)

![WhatsApp Image 2025-10-27 at 22 30 16_b64d0b2f](https://github.com/user-attachments/assets/76f67c13-0832-43df-8661-843ba02a7bd8)


---


RESULT

Thus the sorting of given data was done using 8051 keil software.

---


