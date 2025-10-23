Assignment 1
Chris Herman 

What I built:
-GPR4x4: four 4-bit registers with per-reg load, global clear, and a 4→1 output select
-PC4: 4-bit program counter with reset, increment, and load
-IR4: 4-bit instruction register (loads from memory)
-DRAM16x4: 16×4 RAM with address, data, CS, and R/W
-Top wiring: PC, DRAM, IR, plus an option to load a GPR from DRAM or a manual source

Controls:
-CLK (tick to update)
-CLR (clear GPRs)
-LD_Rx (load reg x)
-SEL_Rx (select reg x to output)
-INC (PC+1)
-LD_PC (load PC)
-RST (PC=0)
-LD_IR (load IR)
-CS (enable RAM)
-RW (1=write, 0=read)
-FROM_MEM (GPR input = DRAM when 1; manual when 0)

Tests:
1. Write to DRAM @ PC=0 — CS=1, RW=1, set DRAM_DATA=0xD, tick CLK  
2. Fetch to IR — RW=0, CS=1, LD_IR=1, tick CLK, IR = 0xD  
3. DRAM, GPR (R1) — FROM_MEM=1, LD_R1=1 (tick), SEL_R1=1, DATA_OUT = 0xD  
4. Manual, GPR (R3) — FROM_MEM=0, GPR_DATA=0x5, LD_R3=1 (tick), SEL_R3=1, DATA_OUT = 0x5 
5. PC increment — INC=1 (tick), PC advances to 0x1
