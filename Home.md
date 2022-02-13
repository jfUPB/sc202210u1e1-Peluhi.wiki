Welcome to the sc202210u1e1-Peluhi wiki!



(TECLAF)
//number1=int.Parse(Console.ReadLine());
//if (number1=70) gotto NEGRO
//else
//goto TECLAF
@KBD
D=M
@70
D=D-A
@NEGRO
D;JEQ
@TECLAF
0;JMP        




(NEGRO)     
//    for (i=0,i<n;i++){
//    arr[i]=-1
//    }
@16384
D=A
@arr
M=D    //arr=16384
//inicializo arr en 16384

@8192
D=A
@n
M=D    //n=8192
//inicializo n en 8192

@i
M=0    //i=0
//inicializo i en 0

(LOOP1)
@i
D=M
@n
D=D-M
@TECLAC
D;JEQ       //if (n==0) goto TECLAC

@arr
D=M
@i
A=D+M
M=-1        //RAM[arr+1]=-1

@i
M=M+1       //i++
@LOOP1
0;JMP     



(TECLAC)
//number1=int.Parse(Console.ReadLine());
//if (number1=67) gotto NEGRO
//else
//goto TECLAC
@KBD
D=M
@67
D=D-A
@BLANCO
D;JEQ
@TECLAC
0;JMP  





(BLANCO)
//    for (i=0,i<n;i++){
//    arr[i]=0
//    }
@16384
D=A
@arr
M=D    //arr=16384
//inicializo arr en 16384

@8192
D=A
@n
M=D    //n=8192
//inicializo n en 8192

@i
M=0     //i=0
//inicializo i en 0


(LOOP2)
@i
D=M
@n
D=D-M
@TECLAF
D;JEQ      //if (n==0) goto TECLAF

@arr
D=M
@i
A=D+M
M=0        //RAM[arr+1]=0

@i
M=M+1
@LOOP2
0;JMP       //i++
  