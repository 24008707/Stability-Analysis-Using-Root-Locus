<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/c9a273e0-8fd2-4dba-ba5f-534a4b6d0414" /># Stability Analysis using Root Locus
## Aim:
To analyse the stability of the system having open loop transfer function, G(S)=K/(S(S+2)(S+5)) using root locus and verify it using MATLAB. 
## Apparatus Required:
Computer with MATLAB software

## Theory:

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/867f820a-6cd6-4afa-9e54-e79c7f479a06" />

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/0e53aff0-d5db-42e0-9cb2-0b936d04ae1d" />

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/4c0be6d9-6fff-4418-8b24-6495cf564948" />

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/c5611727-f5ce-4aa3-9676-6676f37f342c" />


## Procedure:
	Open MATLAB software
	Open a new script file.
	Type the program.
	Save and Execute the program.
	Click on the crossing point of the root locus to find the value of K and poles at the crossing point.
	From the value of K, analyse the stability.

## Program: 

num=1;
den=[1 15 50 0];
sys=tf(num,den);
rlocus(sys);
[k poles]=rlocfind(sys)

## Output:

<img width="1696" height="936" alt="image" src="https://github.com/user-attachments/assets/f980b68c-43de-41d0-bc52-7a7e58c30dbf" />


<img width="532" height="292" alt="image" src="https://github.com/user-attachments/assets/ca62e6d5-57a5-4380-b8cf-00ca25da9c4d" />


## Result:
Thus the root locus for the given transfer function was drawn and verified using MATLAB. The conditions for stability is 0 < k < 66.2632.
