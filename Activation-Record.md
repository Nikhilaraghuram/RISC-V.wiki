Variables that are specific to the process but do not fit in registers, like local arrays or structures, are likewise kept on the stack. The section  of the stack that holds the local variables and stored registers of a procedure is called a Procedure Frame or Activation Record. 

### Calling merge


![image](https://github.com/Nikhilaraghuram/RISC-V/assets/108714280/ac29308e-aed9-4d63-a155-1376dae151c3)

When merge procedure is called activation record is created on the top of the sort activation record. When this call is executed, a new record is created on the top of the stack and the registers are filled with the appropriate values.
