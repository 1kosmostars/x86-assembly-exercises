IDEAL
STUDENT_NAME equ "Ivan Kosmynin"


;---------------------------------------------
; 
; Solution for Chapter 8 Work
;  
; This is personal task - Do not share it with others !!! 
;
;----------------------------------------------- 
 
MODEL small


public  aTom1
public  ZeroToNine2
public  ZeroToNine3
public  Array4 
public  BufferFromEx5
public  BufferToEx5
public  BufferFrom6 
public  BufferTo6
public  BufferTo6Len
public  MyLine7
public  Line7Length
public  MyWords7 
public  MyWords7Length 
public  MyQ8
public  MySum8  
public  MySet9  
public  Count1
public  Count2
public  Count3
public  Num10  
public  BinaryStr10  
public  EndGates11 
public  Gate78 
public  Num12A 
public  Num12B 
public  StrNum13 
public  WordNum13 
public  Num14Word 
public  StrWord14 


public  ShowAxDecimal
public  ex1      
public  ex2      
public  ex3      
public  ex4      
public  ex5      
public  ex6      
public  ex7a     
public  ex7b     
public  ex8      
public  ex9      
public  ex10     
public  ex11     
public  ex12     
public  ex13     
public  ex14c 

stack 256
DATASEG

		;exercise 1
		aTom1 db 13 dup(?), '$'

		;exercise 2
		ZeroToNine2 db 10 dup(?), '$'

		;exercise 3
		ZeroToNine3 db 10 dup (?), '$'
		
		;exercise 4
		Array4 db 100 dup (?), '$'
		
		;exercise 5
		BufferFromEx5 db 0ABh, 16h, 32h, 0FAh, 5h, 0AAh, 3h, 10h, 18h, 1h
		BufferToEx5 db 10 dup (?), '$'

		;exercise 6
		BufferFrom6 db 100 dup (?), '$'					
		BufferTo6 db 100 dup (?), '$'
		BufferTo6Len db  '?'
		
		;exercise 7
		MyLine7 db 20 dup (?), 0Dh
		Line7Length db ?

		;exercise 7b
		MyWords7 dw 10 dup (?) , 0DDDDh
		MyWords7Length db ?
		
		
		;exercise 8
		MyQ8   db   101, 130,30,201, 120, -3,100,255,0
		MySum8 dw ?
		
		;exercise 9
		MySet9 dw  25, 0CCh, 10, 11, 12, 99, 255, 1, 3, 4, 9,0FFFFh
		Count1 db 0
		Count2 db 0
		Count3 db 0
		
		;exercise 10
		Num10 db ?
		BinaryStr10 db 9 dup (?)
		
		;exercise 11
		EndGates11 db ? 
		Gate78   db ?
		
		True11 db "both 7&8 are 1 ",'$'
		False11 db "at least one of the bits 7,8 is 0",'$'
		
		;exercise 12
		Num12A db ?
		Num12B db ?
		
		
		;exercise 13
		StrNum13   db "38534!"
		StringOfNumsLen = ($ - StrNum13)
		WordNum13  dw ?
		 
		
		;exercise 14
		Num14Word   dw ?
	 
		StrWord14   db ?,?,?,?
		

CODESEG


start:
		mov ax, @data
		mov ds,ax


		 

		

		call ex1
		
	 
		call ex2
	 
		 call ex3
	 
		call ex4
	 
		;call ex5
	 
		;call ex6
		 
	 
		;call ex7a
		
		;call ex7b
		
		call ex8
		
		call ShowAxDecimal
	
		
		call ex9
	 
		call ex10
	 
		call ex11
	 
		call ex12
	 
		call ex13
	 
	 
		;mov [Num14Word], 0F70Ch  
 		;call ex14c     ; this will call to ex14b and ex14a
	 
		
		
		
		 ; call TTTTTttttttTTT
	 

exit:
		mov ax, 04C00h
		int 21h

		
	 

		
;------------------------------------------------
;------------------------------------------------
;-- End of Main Program ... Start of Procedures 
;------------------------------------------------
;------------------------------------------------




;================================================
; Description -  Move from 'a' to 'm'  to global var aTom1  
; INPUT: None
; OUTPUT: aTom1 contains letters form a to m
; Register Usage:  AX, BX, CX
;================================================
proc ex1
    push ax 
	push bx
	push cx
		mov al, 'a'
		mov bx, 0
		mov cx, 13
		loopex1:
			mov [aTom1+bx], al
			inc al
			inc bx
		loop loopex1	
@@ret:
	pop cx
	pop bx
	pop ax
    ret
endp ex1





;================================================
; Description: Move from '0' to '9'  to global var ZeroToNine2
; INPUT:  None
; OUTPUT: ZeroToNine2 with characters of nums from 0 to 9
; Register Usage:   AX, BX, CX
;================================================
proc ex2
	push ax 
	push bx
	push cx
		mov al, '0'
		xor bx, bx
		mov cx, 10
		loopex2:
			mov [ZeroToNine2+bx], al
			inc al
			inc bl
			loop loopex2
	@@ret:
	pop cx
	pop bx
	pop ax
	ret
endp ex2





;================================================
; Description: store all numbers from 0 to 9 at address ZeroToNine3
; INPUT:  None
; OUTPUT: ZeroToNine3 with nums from 0 to 9
; Register Usage:   AX, BX, CX
;================================================
proc ex3
	push ax 
	push bx
	push cx
		mov al, 0
		xor bx, bx
		mov cx, 10
		loopex3:
			mov [ZeroToNine3+bx], al
			inc al
			inc bx
		loop loopex3
	@@ret:
	pop cx
	pop bx
	pop ax
	ret

endp ex3



;================================================
; Description: Stores CCh in Array4 100 cells with odd or 
;divisible by 7 addresses
; INPUT:  None
; OUTPUT: Array4
; Register Usage:  ax, bx, cx, dx, si
;================================================
proc ex4
	push ax 
	push bx
	push cx
	push dx
	push si
		mov si, offset Array4
		mov cx, 100
		mov ax, si
		xor dx, dx
		mov bx, 7
		div bx 
		
		ex4loop:
			mov ax, si
			test ax, 1
			jnz ex4check
			cmp dx, 0
			jz ex4check
			returnex4:
			inc si
			inc dx
			cmp dx, 7
			jb ex4continue
			xor dx, dx
			
			ex4continue:
		loop ex4loop
	@@ret:
	pop si
	pop dx
	pop cx
	pop bx
	pop ax
    ret
	
	ex4check:
		mov [byte ptr si], 0CCh
		jmp returnex4
endp ex4





;================================================
; Description: transfers 10 bytes from address BufferFromEx5 to BufferToEx
; INPUT:  BufferFromEx5
; OUTPUT: BufferToEx5
; Register Usage: AX, BX, CX, DX  
;================================================
proc ex5
	push ax 
	push bx
	push cx
	push di
		mov bx, offset BufferFromEx5
		mov di, offset BufferToEx5
		mov cx, 10
		loopex5:
			mov al, [bx]
			mov [di], al
			inc bx
			inc di
		loop loopex5
	@@ret:
	pop di
	pop cx
	pop bx
	pop ax
	ret
endp ex5





;================================================
; Description: Scan 50 bytes starting at BufferFrom6
; and copy all unsigned byte values > 12 into BufferTo6,
; packed contiguously. Store the number of copied bytes
; in BufferTo6Len, ensuring no memory overwrite.
; INPUT:  BufferFrom6
; OUTPUT:BufferTo6, BufferTo6Len
; Register Usage: di, bx, cx, dx, ax
;================================================
proc ex6
	push di 
	push bx
	push cx
	push dx
	push si	
	push ax
		mov di, offset BufferFrom6
		mov si, offset BufferTo6
		xor ax, ax
		mov cx, 50
		loopex6:
			cmp [byte ptr di], 12
			ja ex6transfer
			returnex6:
			inc di
		loop loopex6
		mov [BufferTo6Len], al	
	@@ret:
	pop ax
	pop si
	pop dx
	pop cx
	pop bx
	pop di
    ret
	
	ex6transfer:
		mov bl, [di]
		mov [si], bl
		inc si
		inc al
		jmp returnex6
endp ex6





;================================================
; Description:  calculates length of the string in bytes until 0Dh
; INPUT:  MyLine7
; OUTPUT: Line7Length
; Register Usage:  ax, bx, cx
;================================================
proc ex7a
	push ax
	push bx
	push cx	
		mov bx, offset MyLine7
		xor cx, cx		
		loopex7a:
			mov al, [bx]
			cmp al, 0Dh
			je done7a
			inc cx
			inc bx
			jmp loopex7a	
	done7a:
	mov [Line7Length], cl
	pop cx
	pop BX
	pop ax
    ret
endp ex7a





;================================================
; Description: calculates length of the string of words until 0DDDDh
; INPUT:  MyWords7
; OUTPUT: MyWords7Length
; Register Usage:   ax, bx, cx
;================================================
proc ex7b
    push ax
	push bx
	push cx	
		mov bx, offset MyWords7
		xor cx, cx	
		loopex7b:
			mov ax, [bx]
			cmp ax, 0DDDDh
			je done7b
			inc cx
			add bx, 2
			jmp loopex7b	
	done7b:
	mov [MyWords7Length], cl
	pop cx
	pop bx
	pop ax
    ret
endp ex7b





;================================================
; Description: sums all numbers greater than 100 from MyQ8
; INPUT:  MyQ8
; OUTPUT: MySum8
; Register Usage:  ax, bx, dx
;================================================
proc ex8
	push ax
	push bx
	push dx
		
		mov bx, offset MyQ8
		xor dx, dx
		
		loopex8:
			mov al, [bx]
			cmp al, 0
			je exitex8
			cmp al, 100
			jle skip8
			xor ah, ah
			add dx, ax
			skip8:
			inc bx
			jmp loopex8

	exitex8:
	mov [MySum8], dx
	pop dx
	pop bx
	pop ax
    ret
endp ex8





;================================================
; Description: Counts positive, negative and zero 
; values in MySet9
; INPUT:  MySet9
; OUTPUT: Count1, Count2, Count3
; Register Usage:  ax, bx, cx, dx
;================================================
proc ex9
 push ax
	push bx
	push cx
	push dx	
		mov bx, offset MySet9
		xor cl, cl         
		xor ch, ch         
		xor dl, dl         		
		loopex9:
			mov ax, [bx]
			cmp ax, 0FFFFh
			je exitex9
			cmp ax, 0
			je zeroex9
			jl negativeex9
			inc cl
			jmp nextex9			
		negativeex9:
			inc ch
			jmp nextex9			
		zeroex9:
			inc dl			
		nextex9:
			add bx, 2
			jmp loopex9		
	exitex9:
	mov [Count1], cl
	mov [Count2], ch
	mov [Count3], dl	
	@@ret:
	pop dx
	pop cx
	pop bx
	pop ax

    ret
endp ex9





;================================================
; Description: Converts byte Num10 to binary string
; and prints it
; INPUT:  
; OUTPUT: BinaryStr10 contains binary representation + 'B'
; Register Usage:  ax, bx, cx, dx
;================================================
proc ex10
	push ax
	push bx
	push cx
	push dx	
		mov al, [Num10]
		mov bx, offset BinaryStr10
		mov cx, 8
		
		loopex10:
			shl al, 1
			jc oneex10
			mov [byte ptr bx], '0'
			mov dl, '0'
			jmp printex10		
		oneex10:
			mov [byte ptr bx], '1'
			mov dl, '1'		
		printex10:
			push ax
			mov ah, 2
			int 21h
			pop ax
			inc bx
			loop loopex10
		mov [byte ptr bx], 'B'
		mov dl, 'B'
		mov ah, 2
		int 21h	
	@@ret:
	pop dx
	pop cx
	pop bx
	pop ax

    ret
endp ex10





;================================================
; Description: Checks if bits 7 and 8 in EndGates11
; are both 1
; INPUT:  
; OUTPUT: Gate78 = 'T' or 'F', prints message
; Register Usage:  ax, si
;================================================
proc ex11
	push ax
	push si
		mov al, [EndGates11]
		and al, 11000000b
		cmp al, 11000000b
		je bothsetex11
		mov [byte ptr Gate78], 'F'
		mov si, offset False11
		jmp printex11		
	bothsetex11:
		mov [byte ptr Gate78], 'T'
		mov si, offset 	True11	
	printex11:
		mov ah, 9
		int 21h		
	@@ret:
	pop si
	pop ax
    ret
endp ex11





;================================================
; Description: Checks if Num12A is in range 10-70 
; and copies to Num12B
; INPUT:  
; OUTPUT: Num12B = Num12A if in range
; Register Usage:  ax
;================================================
proc ex12
	push ax	
		mov al, [Num12A]
		cmp al, 10
		jb skipex12
		cmp al, 70
		ja skipex12
		mov [Num12B], al		
	skipex12:	
	@@ret:
	pop ax
    ret
endp ex12





;================================================
; Description: Converts string StrNum13 to number WordNum13
; INPUT:  
; OUTPUT: WordNum13 contains numeric value
; Register Usage:  ax, bx, cx, dx, si
;================================================
proc ex13
	push ax
	push bx
	push cx
	push dx
	push si	
		mov si, offset StrNum13
		xor ax, ax
		xor cx, cx		
		loopex13:
			mov bl, [si]
			cmp bl, '!'
			je doneex13
			cmp bl, ' '
			je nextex13
			sub bl, '0'
			mov dx, 10
			mul dx
			xor bh, bh
			add ax, bx
			inc cx
			cmp cx, 5
			jae doneex13			
			nextex13:
			inc si
			jmp loopex13		
	doneex13:
	mov [WordNum13], ax		
	@@ret:
	pop si
	pop dx
	pop cx
	pop bx
	pop ax
	ret
endp ex13





;================================================
; Description: Converts lower 4 bits of AL to hex character
; INPUT: AL
; OUTPUT: DL
; Register Usage: ax, dx 
;================================================
proc ex14a
	push ax	
		and al, 0Fh
		cmp al, 9
		jbe digitex14a
		add al, 'A' - 10
		jmp doneex14a		
	digitex14a:
		add al, '0'		
	doneex14a:
		mov dl, al	
	@@ret:
	pop ax
	ret
endp ex14a





;================================================
; Description:  Converts byte AL to two hex characters
; INPUT: al  
; OUTPUT: DH = high digit DL = low digit
; Register Usage:  ax, cx, dx
;================================================
proc ex14b
	push ax
	push cx
		mov cl, al
		call ex14a
		push dx
		mov al, cl
		shr al, 4
		call ex14a
		mov dh, dl
		pop dx		
	@@ret:
	pop cx
	pop ax
	ret
endp ex14b





;================================================
; Description: 
; INPUT: Num14Word 
; OUTPUT: StrWord14 contains 4 hex digits
; Register Usage:  ax, bx, dx
;================================================
proc ex14c
	push ax
	push bx
	push dx	
		mov ax, [Num14Word]
		mov bx, offset StrWord14
		mov al, ah
		call ex14b
		mov [bx], dh
		mov [bx+1], dl
		mov ax, [Num14Word]
		call ex14b
		mov [bx+2], dh
		mov [bx+3], dl
		
	@@ret:
	pop dx
	pop bx
	pop ax
	ret
endp ex14c







;================================================
; Description: print bytes to the screen ax times
; INPUT: bx = pointer to the bytes , ax = how many bytes
; OUTPUT: screen
; Register Usage:  ax ,bx 
;================================================
proc printBytesAXTimes
	push cx
	push dx
	
	mov cx,ax
@@ag:
	mov dl, [bx]
	mov ah,2
	int 21h
	inc bx
	loop @@ag
	
	pop dx
	pop cx
	ret
endp printBytesAXTimes





; guess what this proc does ?
; without good names and lack of description, 
; no comments .... it is very difficult
;================================================
; Description -  ??????????????????????? 
; INPUT: ????
; OUTPUT: ?????
; Register Usage: ????????????
;================================================
proc TTTTTttttttTTT
	
	mov bx,ax
	mov cx,4
CHChchchchc:
	
	mov dx,0f000h
	and dx,bx
	rol dx, 4          
	cmp dl, 9
	ja PPPFFFFpppfffff
	add dl, 48
	jmp ZzzzZzzZZZZ

PPPFFFFpppfffff:	 
	add dl, '7'

ZzzzZzzZZZZ:
	mov ah, 2
	int 33
	shl bx,4
	loop CHChchchchc
	
	ret
endp TTTTTttttttTTT





;================================================
; Description - Write on screen the value of ax (decimal)
;               the practice :  
;				Divide AX by 10 and put the Mod on stack 
;               Repeat Until AX smaller than 10 then print AX (MSB) 
;           	then pop from the stack all what we kept there and show it. 
; INPUT: AX
; OUTPUT: Screen 
; Register Usage:   
;================================================
proc ShowAxDecimal
	push ax
	push bx
	push cx
	push dx

	; check if negative
	test ax,08000h
	jz PositiveAx
		
	;  put '-' on the screen
	push ax
	mov dl,'-'
	mov ah,2
	int 21h
	pop ax

	neg ax ; make it positive
PositiveAx:
	mov cx,0   ; will count how many time we did push 
	mov bx,10  ; the divider

put_mode_to_stack:
	xor dx,dx
	div bx
	add dl,30h
	; dl is the current LSB digit 
	; we cant push only dl so we push all dx
	push dx    
	inc cx
	cmp ax,9   ; check if it is the last time to div
	jg put_mode_to_stack

	cmp ax,0
	jz pop_next  ; jump if ax was totally 0
	add al,30h  
	mov dl, al    
	mov ah, 2h
	int 21h        ; show first digit MSB
	   
pop_next: 
	pop ax    ; remove all rest LIFO (reverse) (MSB to LSB)
	mov dl, al
	mov ah, 2h
	int 21h        ; show all rest digits
	loop pop_next

	mov dl, ','
	mov ah, 2h
	int 21h

	pop dx
	pop cx
	pop bx
	pop ax

	ret
endp ShowAxDecimal

END start
 