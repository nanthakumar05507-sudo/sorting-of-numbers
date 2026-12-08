# Sorting-of-numbers
## Aim
To write and execute an Assembly Language Program for sorting data in Ascending and  descending order using 8051 microcontroller on Keil software.
---

## Apparatus Required
- Personal Computer  
- Keil µVision software  
---

## Algorithm(ASCENDING ORDER)
1. Initialize the register **R7** with count (number of elements).  
2. Get the first two elements into two registers.  
3. Compare the two elements:  
   - If the value in register **R0** is lower, exchange **A** and **R0** data.  
   - Otherwise, increment pointer and decrement register **R7**.  
4. Check if **R7 = 0** → if yes, move the register **R0 & A**.  
5. Increment pointer and decrement **R7**.  
6. If **R7 ≠ 0**, repeat from Step 2.  
7. Otherwise, stop the program.  
---

## Program (Ascending order)

<img width="537" height="661" alt="Screenshot 2026-12-04 104652" src="https://github.com/user-attachments/assets/0e6d96e6-6835-4044-8bd2-7f99016f913c" />




## OUTPUT(Ascending order)
<img width="1599" height="899" alt="WhatsApp Image 2026-12-08 at 21 12 05" src="https://github.com/user-attachments/assets/f56134a1-2558-43dd-b6ef-e317bdff3d47" />

<img width="1092" height="507" alt="Screenshot 2026-12-04 104716" src="https://github.com/user-attachments/assets/6fc3da26-739e-4f3d-be75-999b70a0e0ba" />


---

## Algorithm(Descending order)
1. Initialize the register **R7** with count.  
2. Get first two elements in two registers.  
3. Compare the two elements of data:  
   - If the value of **R0** register is high, then exchange **A** and **R0** data.  
   - Else, increment pointer and decrement register **R7**.  
4. Check if **R7 = 0**, then move the contents of **R0** and **A**.  
5. Again increment pointer and decrement **R7**.  
6. Check if **R7 = 0**:  
   - If **No**, repeat the process from Step 2.  
   - If **Yes**, stop the program.  
---
## Program (Descending order)



<img width="672" height="696" alt="Screenshot 2026-12-04 104740" src="https://github.com/user-attachments/assets/50f35717-f127-4452-9615-3c40e69211be" />





## OUTPUT(Descending order)
<img width="1599" height="899" alt="WhatsApp Image 2026-12-08 at 21 14 57" src="https://github.com/user-attachments/assets/2ffd226f-a597-47a6-b493-744be9025100" />
<img width="1063" height="345" alt="Screenshot 2026-12-04 104803" src="https://github.com/user-attachments/assets/907bf336-d315-4531-aaf9-b6df322ece8b" />

## RESULT:
Thus the sorting of given data was done using 8051 keil software.

