## CPU
```
CHIP CPU {

    IN  inM[16],         // M value input  (M = contents of RAM[A])
        instruction[16], // Instruction for execution
        reset;           // Signals whether to re-start the current
                         // program (reset==1) or continue executing
                         // the current program (reset==0).

    OUT outM[16],        // M value output
        writeM,          // Write to M? 
        addressM[15],    // Address in data memory (of M)
        pc[15];          // address of next instruction

    PARTS:
    // Put your code here:
    //Decoder
    Or16(a=false,b=instruction,out[15]=isC,out[12]=a,out[11]=c1,out[10]=c2,out[9]=c3,out[8]=c4,
         out[7]=c5,out[6]=c6,out[5]=d1,out[4]=d2,out[3]=d3,out[2]=j1,out[1]=j2,out[0]=j3);
    
    Mux16(a=instruction,b=ALUout,sel=isC,out=M1out);//判斷是C指令還是A指令

    //Cb:A||(isC&&d1) ==> dest中有A的要寫入，所以是d1=1時要寫入
    Not(in=isC,out=isA); 
    And(a=isC,b=d1,out=Aand);
    Or(a=isA,b=Aand,out=Aload);

    //A register
    ARegister(in=M1out,load=Aload,out=Aout,out[0..14]=addressM);

    //D register
    And(a=isC,b=d2,out=Dload);
    DRegister(in=ALUout,load=Dload,out=Dout);

    //Cd
    Mux16(a=Aout,b=inM,sel=a,out=M2out);
    ALU(x=Dout,y=M2out,zx=c1,nx=c2,zy=c3,ny=c4,f=c5,no=c6,out=outM,out=ALUout,zr=zr,ng=ng);
    
    //WriteM
    And(a=isC,b=d3,out=writeM);

    //Cg
    And(a=ng,b=j1,out=JLT); //ng&&j1 
    And(a=zr,b=j2,out=JEQ); //zr&&j2
    Or(a=ng,b=zr,out=ngzr); 
    Not(in=ngzr,out=gt);    //如果不是ng||zr就是gt
    And(a=gt,b=j3,out=JGT); //gt&&j3
    Or(a=JLT,b=JEQ,out=LE);
    Or(a=LE,b=JGT,out=J);
    And(a=isC,b=J,out=PCload);
    //PC
    PC(in=Aout,load=PCload,reset=reset,inc=true,out[0..14]=pc);

}
```
## Memory
```
// This file is part of www.nand2tetris.org
// and the book "The Elements of Computing Systems"
// by Nisan and Schocken, MIT Press.
// File name: projects/05/Memory.hdl

/**
 * The complete address space of the Hack computer's memory,
 * including RAM and memory-mapped I/O. 
 * The chip facilitates read and write operations, as follows:
 *     Read:  out(t) = Memory[address(t)](t)
 *     Write: if load(t-1) then Memory[address(t-1)](t) = in(t-1)
 * In words: the chip always outputs the value stored at the memory 
 * location specified by address. If load==1, the in value is loaded 
 * into the memory location specified by address. This value becomes 
 * available through the out output from the next time step onward.
 * Address space rules:
 * Only the upper 16K+8K+1 words of the Memory chip are used. 
 * Access to address>0x6000 is invalid. Access to any address in 
 * the range 0x4000-0x5FFF results in accessing the screen memory 
 * map. Access to address 0x6000 results in accessing the keyboard 
 * memory map. The behavior in these addresses is described in the 
 * Screen and Keyboard chip specifications given in the book.
 */

CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    // Put your code here:
    Not(in=address[14],out=Nad);
    And(a=address[14],b=load,out=Sload);
    And(a=Nad,b=load,out=Rload);

    RAM16K(in=in,address=address[0..13],load=Rload,out=R);
    Screen(in=in,address=address[0..12],load=Sload,out=S);
    Keyboard(out=kout);

    Mux16(a=S,b=kout,sel=address[13],out=outSk);
    Mux16(a=R,b=outSk,sel=address[14],out=out);
}
```
## Computer
```
// This file is part of www.nand2tetris.org
// and the book "The Elements of Computing Systems"
// by Nisan and Schocken, MIT Press.
// File name: projects/05/Computer.hdl

/**
 * The HACK computer, including CPU, ROM and RAM.
 * When reset is 0, the program stored in the computer's ROM executes.
 * When reset is 1, the execution of the program restarts. 
 * Thus, to start a program's execution, reset must be pushed "up" (1)
 * and "down" (0). From this point onward the user is at the mercy of 
 * the software. In particular, depending on the program's code, the 
 * screen may show some output and the user may be able to interact 
 * with the computer via the keyboard.
 */

CHIP Computer {

    IN reset;

    PARTS:
    // Put your code here:
    ROM32K(address=pc,out=instruction);
    CPU(inM=inM,instruction=instruction,reset=reset,writeM=writeM,outM=outM,addressM=addressM,pc=pc);
    Memory(in=outM,address=addressM,load=writeM,out=inM);
}
```