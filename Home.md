1.	Factorial of a  number

	Problem definition:
Find out the factorial of a given number
	Algorithm:

Algorithm Factorial(N)

IF N = 0  THEN:
Return 1
Else
Return Factorial(N-1)*N

End If

	Prolog Code :

   /*factorial of a number*/
domains

predicates

fact(integer,integer)

clauses

fact(X,_):-
             X<0,
write(undefined),
fail.
fact(0,1).

fact(Number,Answer):-

             Number>0,

Decreased = Number -1,

fact(Decreased,Prevfact),

Answer=Prevfact*Number.



	Output:
	  
2. GCD of two numbers

	Problem definition:
Find out the Greatest Common Divisor  of two numbers

	Algorithm:
Input: Two integers A and B
Output: An integer which is the GCD of A and B
Function gcd(a, b)
if a = 0
return b
end if
while b ≠ 0
if a > b
a  a − b
else
b  b − a
end if
End while
return a


	Prolog Code :

/*GCD of two numbers*/
domains

predicates

gcd(integer,integer,integer)

clauses

gcd(Same,Same,Same).

gcd(Big,Small,Answer):-

Big>Small,
	
Temp = Big - Small,

gcd(Temp,Small,Answer).

gcd(Small,Big,Answer):-
	
Big>Small,

Temp = Big - Small,

gcd(Temp,Small,Answer).



	Output:

 
3.	Fibonacci series

	Problem definition:
Find out the Fibonacci series
	Algorithm:

Input: integer N such that N>0
Output: A sequence of integer numbers

Function Fib is

IF N=0 THEN:
return 0
ELSE if N=1
return 1
ELSE
return Fib(N-1)+Fib(N-2)
END IF

END Fib

	Prolog Code :
/*print the fibonacci series*/
domains

predicates

fibo(integer)
cal(integer,integer,integer)
clauses
fibo(N):-
N<0,
write("undefined"),fail.

fibo(N):-
N>=0,
write("0"),nl,
cal(X,Y,N).

fibo(-1):-!.

cal(0,1,1):-!.

cal(Prev,Next,Answer):-

Decrease = Answer - 1,

cal(NewPrev,NewNext,Decrease),

Next=NewNext + NewPrev,

Prev=NewNext,

write(NewNext),nl.


/*Another Solution to find Nth Fibonacci number*/
fib(N,F) :-
    integer(N),
    N>1,
    N1 is N-1,
    fib(N1,F1),
    N2 is N-2,
    fib(N2,F2),
    F is F1+F2.
fib(1,1).
fib(0,1).





	Output:
             
4.	Towers of Hanoi
	Problem definition:
Find out the solution of the famous towers of Hanoi problem
	Algorithm:
FUNCTION MoveTower(disk, source, dest, spare):
IF disk == 0, THEN:
move disk from source to dest
ELSE:
MoveTower(disk - 1, source, spare, dest)   // Step 1 above
move disk from source to dest              // Step 2 above
MoveTower(disk - 1, spare, dest, source)   // Step 3 above
END IF

	Prolog Code :

/*the tower of hanoi problem*/
domains

predicates
hanoi(integer)
dohanoi(integer,symbol,symbol,symbol)
move(symbol,symbol)
clauses
hanoi(N):-N<0,
write("undefined"),fail.

hanoi(N):-
N>0,
dohanoi(N,source,temporary,destination).

dohanoi(0,_,_,_):-!.

dohanoi(N,Source,Temp,Dest):-

Decrease = N-1,

dohanoi(Decrease,Source,Dest,Temp),

move(Source,Dest),

dohanoi(Decrease,Temp,Source,Dest).

move(S,D):-

write("move top disk from ",S," to ",D),nl.




	Output:

 

5.	Eight Queens
	Problem definition:
Find out the solution of the famous 8 queen problem
	Algorithm:
//initialize row, then find
//first acceptable solution for self and
//neighbor
//advance advance row and find next
//acceptable solution
//canAttack-see whether a position can
//be attacked by self or neighbors

//initialize


//row:current row number (changes)
//column:column number (fixed)
//neighbor:neighbor to left (fixed)


function queen.initialize(col, neigh)->boolean

/* initialize our column and neighbor values */

column := col
neighbor := neigh

/* start in row 1 */

row := 1
return findSolution;

end



function queen.findSolution ->boolean

/* test positions */

while neighbor.canAttack(row, column) do
if not self.advance then
return false

/* found a solution */

return true

end


function queen.advance -> boolean

/* try next row */

if row<8 then begin
row := 	row + 1
return self.findSolution
end

/* cannot go further */
/* move neighbor to next solution */

if not neighbor.advance then
return false

/* start again in row 1 */

row := 1
return self.findSolution

end


procedure print
neighbor.print
write row, column
end



Function queen.catattack(testrow,testcolumn) ->boolean
/*test for same row*/
if row=testrow then
return true
/*test diagonals*/
columndifference:=testcolum,n-column

If ( row+columndifference =testrow ) or ( row-columndifference=testrow) then
return true
/*we cant attack,see if neighbour can*/

return neighbour.canattack(testrow,testcolumn)

	Prolog Code :

domains
list=integer*
predicates
add(integer,list,list)
perm(list,list)
safe(list)
sol(list)
noattack(integer,list,integer)
clauses
add(X,L,[X|L]).
add(X,[Y|L],[Y|Z]):-
add(X,L,Z).

perm([X|L],P):-
perm(L,M),
add(X,M,P).
perm([],[]).

sol(P):-
perm([1,2,3,4,5,6,7,8],P),
safe(P).
safe([]):-!.

safe([X|Y]):-

noattack(X,Y,1),

safe(Y).

noattack(_,[],_):-!.

noattack(X,[Y|L],D):-

X<>Y,
X-Y<>D,
Y-X<>D,
M=D+1,
noattack(X,L,M).





	Output:

 
     
        

	 

	 

	 


	 
6.	Bubble sort

	Problem definition:
Implement the bubble sort algorithm
	Algorithm:

BubbleSort( int a[], int n)
Begin
for i  1 to n-1
sorted  true
for j  0 to n-1-i
if a[j] > a[j+1] then
temp  a[j]
a[j]  a[j+1]
a[j+1]  temp
sorted  false
end for
if sorted then
break from i loop
end for
End

	Prolog Code :
Domains
list = integer*.

Predicates
bubblesort(list,list).
swap(list,list).

Clauses
bubblesort(InputList,SortList) :-
swap(InputList,List) , ! ,
write(List),
bubblesort(List,SortList).
bubblesort(SortList,SortList).

swap([X,Y|List],[Y,X|List]) :- X > Y.
swap([Z|List],[Z|List1]) :- swap(List,List1).





	Output:

 
7.	Palindrome

	Problem definition:
Check if a string is palindrome or not

	Algorithm:
Input:A array of characters in A[1.. N]
Output: Boolean value , True if palindrome else false
left <-1
right<-N
I<-0
While  I < N/2 do
If A[left]!=A[Right] then
Return false
Else
Left :=Left+1
Right:=Right+1
End If
End while
Return true



	Prolog Code :

domains

list=integer*

predicates
reverse(list,list,list)
palin(list)

clauses

reverse([],X,X).

reverse([X|L],L1,L2):-

reverse(L,[X|L1],L2).
palin(L):-
reverse(L,[],L1),
L=L1.


	Output:

 
8.	Number of elements in a list
	Problem definition:
Find out the number of element of elements in a list
	Algorithm:
Input: A non-empty list of numbers L.
Output: An integer which is the total number of elements in the list L.

Set count to 0
while L is not NULL do

count:=count+1

end while

Display count

	Prolog Code :
domains

list=integer*

predicates

count(list,integer)
clauses

count([First|Rest],Answer):-

count(Rest,Temp),

Answer=Temp+1.


	Output

 
9.	Sum of elements in a list
	Problem definition:
Find out the sum of all the elements in a list
	Algorithm:

Input: A non-empty list of numbers in an array L[1..N].
Output: An integer which is the sum of all the elements in the list L.

Set sum to 0
For I in 1 to N do
sum:=sum+L[I]
End For

Display sum



	Prolog Code :

domains

list=integer*

predicates

sum(list,integer)
clauses

sum([X],X).

sum([First|Rest],Answer):-

sum(Rest,Temp),

Answer=Temp+First.


	Output

 
10.	Insert an element in the beginning of a list

	Problem definition:
Insert an element in the first position/index of a given list of elements

	Algorithm:
Input: A non-empty list of integer numbers in an array L[1..N] and a integer P
Output: A new list L1[1..N+1] containing the element P in 1st position
For I in N downto 1 do
L[I+1]  L[I]
End For
L[1]  P
End

	Prolog Code :
domains

list=integer*

predicates

insbeg(integer,list,list)

clauses

insbeg(X,L,[X|L]).



	Output:

 


11.	Insert an element in the end of a list

	Problem definition:
Insert an element in the end of a given list
	Algorithm:
Input: A non-empty list of integer numbers in an array L[1..N] and a integer P
Output: A  list L[1..N+1] containing the element P in (N+1)th position

L[N+1]  P
End.

	Prolog Code :
domains

list=integer*

predicates

insend(integer,list,list)

clauses

insend(L,[],[L]).

insend(Element,[First|Rest],[First|Answer]):-

insend(Element,Rest,Answer).



	Output:
 


12.	Find the value of AB
	Problem definition:
Find out the value when a is multiplied with itself (b-1) times
	Algorithm:
Input: An integer value A and B
Output: An integer value when A is multiplied B times

Function Power(A,B)
If B=0 then
Return 0
Else
Temp1:-- B – 1
Return A*Power(A,Temp1)
End Power


	Prolog Code :
domains

predicates
power(real,real,real)
clauses
power(_,0,1):-!.

power(Number,Index,Answer):-

Index>0,

DecreasedIndex = Index - 1,

power(Number,DecreasedIndex,PrevAnswer),

Answer = Number * PrevAnswer.


power(Number,Index,Answer):-
Index<0,
NewIndex=Index * -1,
power(Number,NewIndex,NegAnswer),
Answer = (1 / NegAnswer).





	Output:

 
13.	Linear Search
	Problem definition:
Search an element in a given list
	Algorithm:
Input: A list of integers L[1..N] and an integer S
Output: True if S exists in the list L and false otherwise

Set Flag to 0
For I in 1 to N do
If L[I]=S then
Set Flag to 1
IndexI
End if
End For

If Flag=1 then
Display “Found at”
Display Index
Else
Display “Not Found “


End if
End


	Prolog Code :
domains

list=integer*

predicates

search(integer,list,integer)
clauses

search(First,[First|_],Index):-

I = Index+1,
write("Found at index",I).

search(_,[],_):-

write("Not found").

search(First,[_|List],Index):-

Newindex=Index+1,

search(First,List,NewIndex).



	Output:

 


14.	Permutation of a list


	Problem definition:
Find out all possible permutation of a given list of elements
	Algorithm:
Input: A list of Integers A[1..N]
Output: Permutation of the list A

Function Permute (A, I, N)

If I=N then
Display A
Else
For J  I to N do
Swap (A [I], A [J])
Permute (A, I+1, N)
Swap (A [I], A [J])
End For

End If
End Permute

Function Swap(X[M], Y[N])

Temp  X[M]
X[M] = Y[N]
Y [N] Temp
End Swap

	Prolog Code:

domains
list=integer*
predicates
add(integer,list,list)
perm(list,list)
clauses
add(X,L,[X|L]).
add(X,[Y|L],[Y|Z]):-
add(X,L,Z).

perm([X|L],P):-
perm(L,M),
add(X,M,P).
perm([],[]).




	Output:

 


15.	Reverse of a list

	Problem definition:
Find out the reverse of a given list
	Algorithm:
Input: A list of integers in a array L[1..N]
Output: A permutation of L such that the elements be in the reversed order as was in the original list

Set J to 0
For I in N downto 1 do
T[J]  L[I]
J:=J+1
End For



	Prolog Code:

domains

list=integer*

predicates

rev(list,list)
reverse(list,list,list)

insend(integer,list,list)

clauses

insend(L,[],[L]).

insend(Element,[First|Rest],[First|Answer]):-

insend(Element,Rest,Answer).

rev([X],[X]).

rev([First|Rest],Answer):-

rev(Rest,Restrev),

insend(First,Restrev,Answer).


/*Another Method*/

reverse([],X,X).

reverse([X|L],L1,L2):-

reverse(L,[X|L1],L2).



	Output:

 
16.	Max of a list
	Problem definition:
Find out the maximum element of a given list of elements
	Algorithm:
Input: A list of integers in an array L[1..N]
Output: An integer which is the maximum element in list L

Set Max to L[1]
For I in 1 to N do
If Max < L[I] then
Max  L[I]
End If
End For
Display Max

	Prolog Code :
domains
list=integer*

predicates
max(integer,integer,integer)
maxlist(list,integer)
min(integer,integer,integer)

clauses

max(X,Y,X):-X>Y,!.
max(X,Y,Y):-Y>X.

min(X,Y,X):-X<Y,!.
min(X,Y,Y):-Y<X.

maxlist([X],X).
maxlist([First|Rest],Answer):-

maxlist(Rest,Temp),

max(First,Temp,Answer).


	Output:
 


17.	GCD of a list

	Problem definition:
Find out the GCD of a list of integers
	Algorithm:
Input: A list of integers in an array L[1..N]
Output: An integer which is the GCD of all the elements in the list

Function gcd(a, b)
if a = 0
return b
end if
while b ≠ 0
if a > b
a  a − b
else
b  b − a
end if
End while
return a
End

Function GCDLIST(L)

For I in 1 to N-1 do
Temp := gcd(L[I],L[I+1])
L[I+1] Temp
End for
End GCDLIST

Display Temp

	Prolog Code:
domains
list=integer*
predicates

gcd(integer,integer,integer)
gcdlist(list,integer)

clauses

gcd(Same,Same,Same).

gcd(Big,Small,Answer):-

Big>Small,

Temp = Big - Small,

gcd(Temp,Small,Answer).

gcd(Small,Big,Answer):-

Big>Small,

Temp = Big - Small,

gcd(Temp,Small,Answer).

gcdlist([First|Rest],Answer):-

gcdlist(Rest,Temp),

gcd(First,Temp,Answer).

gcdlist([X],X).


	Output:

 


18.	Armstrong Number

	Problem definition:

	Algorithm:
Input: An integer N
Output: A boolean value, True if N is an Armstrong number , Fasle otherwise

Function Power(A,B)
If B=0 then
Return 0
Else
Temp1:-- B – 1
Return A*Power(A,Temp1)
End Power

Algorithm ArmstrongNumber(N)
N1  N
Set Sum to 0

While N != 0 DO

Rem := N MOD 10
Cube := Power(Rem,3)
Sum := Sum + Cube
N := N/10

If Sum = N1 then
DISPLAY"angstrom"
Else
DISPLAY "not angstrom"
End ArmstrongNumber

	Prolog Code:


domains

predicates
Armstrong(integer)
Arm(integer,integer,integer)
Armst(integer,integer)
Armstr(integer,integer,integer,integer)


clauses

Armstrong(0).
Armstrong(1).
Armstrong(X):-X>0,
     R=X mod 10,
     Armst(X,R).
Armst(X,R):- R>=5,
           S=R*R*R,
     Y=X/10,
     Y =Y-1,
     Arm(Y,X,S).
Armst(X,R):- R<5,
 S=R*R*R,
 Y= X/10,
 Arm(Y,X,S).
Arm(Z,X,S):-Z>0,
   R= Z mod 10,
   Armstr(Z,X,S,R).
Arm(Z,X,S):-Z=0,
X=S.
Armstr(Z,X,S,R):-R>=5,
T=R*R*R,
Y= Z/10,
P=Y-1,
M = S+T,
Arm(P,X,M).
Armstr(Z,X,S,R):-R<5,
T=R*R*R,
Y = Z/10,
M = S + T,
Arm(Y,X,M).



	Output:


 
19.	 Delete nth element from a list


	Problem Definition:

	Algorithm

	Prolog Code:
/*To delete nth element from the list*/


Domains
slist=symbol*
ilist=integer*
clist=char*
rlist=real*
Predicates
deleten(slist,integer,slist)
deleten(ilist,integer,ilist)
deleten(clist,integer,clist)
deleten(rlist,integer,rlist)
Clauses
deleten(L,0,L):-!.
deleten([_|T],1,T):-!.
deleten([H|T],N,[H|T1]):-
N1=N-1,
deleten(T,N1,T1).


	Output

 



20.	Prime Number

	Problem Definition

	Algorithm

	Prolog Code

Domains

Predicates

divisible(integer,integer)
isprime(integer)

clauses

divisible(X, Y):-
N = Y*Y,
N <= X,
X mod Y = 0.

divisible(X, Y):-
Y < X,
Y1 = Y + 1,
divisible(X, Y1).

isprime(X):-
Y = 2, X > 1 ,
not(divisible(X, Y)).

	Output


	 

21.	Intersection of two list


	Problem Definition

	Algorithm


	Prolog Code

Domains
ilist=integer*
Predicates
intersect(ilist,ilist,ilist)
member(integer,ilist)
Clauses
intersect([],_,[]).
intersect([X|L],Set,[X|Z]):-
member(X,Set),!,	
intersect(L,Set,Z).
intersect([X|L],Set,Z):-
	not(member(X,Set)),
intersect(L,Set,Z).
member(Element,[Element|_]):-!.
member(Element,[_|Tail]):-
	member(Element,Tail).
	 

22.	Union of two list
	Problem Definition

	Algorithm

	Prolog Code:

Domains
ilist=integer*
Predicates
union(ilist,ilist,ilist)
member(integer,ilist)
Clauses
union([],Set,Set).
union([X|L],Set,Z):-
member(X,Set),!,
union(L,Set,Z).
union([X|L],Set,[X|Z]):-
not(member(X,Set)),!,
union(L,Set,Z).
member(Element,[Element|_]):-!.
member(Element,[_|Tail]):-
		member(Element,Tail).



	Output:
	  
23.	Merge two ordered list to form a ordered list
	Problem Definition

	Algorithm

	Prolog Code

/*To merge two ordered lists to form 1 ordered list.*/


Domains
slist = symbol*
clist = char*
ilist = integer*
rlist = real*
Predicates
merge(slist,slist,slist)
merge(clist,clist,clist)
merge(ilist,ilist,ilist)
merge(rlist,rlist,rlist)
Clauses
merge([],[],[]).
merge(L,[],L).
merge([],L,L).
merge([H1|T1],[H2|T2],[H1|T]):-H1<=H2,
merge(T1,[H2|T2],T).
merge([H1|T1],[H2|T2],[H2|T]):-H1>H2,
merge([H1|T1],T2,T).


	Output

24.	Split a list to form two list such that one contain the smaller numbers than a given number and other greater
	Problem Definition

	Algorithm

	Prolog Code



/*To split a list into 2 lists such that one contains all the smaller numbers than a given number and other greater.*/
Domains
rlist = real*
Predicates
split(rlist,real,rlist,rlist)
Clauses
split([],_,[],[]).
split([H|T],X,[H|T1],T2):-H<=X,
split(T,X,T1,T2).
split([H|T],X,T1,[H|T2]):-H>X,
split(T,X,T1,T2).


	Output
25.	Missionaries and Cannibals problem

	Problem Definition
	Algorithm

import java.util.*;  // so we can use Queue etc.
 
class State{
   int m;  // number of missionaries on the left bank;
   int c;  // number of cannibals on the left bank;
   int b;  // 0 for boat on left bank, 1 for boat on the right;
   State pred;  // predecessor,  what state we came from.
 
  State()
   { // construct the start state (3,3,L)
     m = 3;
     c = 3;
     b = 0;
   }
   State(State s)
   { m = s.m;
     c = s.c;
     b = s.b;
   }
   State(int M, int C, int B)
   {  m = M; c = C; b = B;
   }
   boolean legal()
   /* test legality of this */
   { if(m < 0 || m > 3 || c<0 || c > 3) return false;
     if(3-m < 0 || 3-m > 3  || 3-c <0 || 3-c > 3) return false;
     if(m > 0 && c > m) return false;
     if(3-m >0 && 3-c > 3-m) return false;
     return true;
   }
 
   /** return state resulting from this by moving Mis missionaries and Can
   *   cannibals across the river.
   */
   State move(int Mis, int Can)
   { State ans = new State(this);
     if(b == 0)
        { ans.m = m - Mis;
          ans.c = c - Can;
          ans.b = 1;
        }
     else
        { ans.m = m + Mis;
          ans.c = c + Can;
          ans.b = 0;
        }
     ans.pred = this;
     return ans;
   }
 
   void display()
   /* display this on the screen */
   { System.out.println(m + " " + c + " " + (b == 0 ? 'L' : 'R'));
   }
 }
 
 
public class MissionariesAndCannibalsBFS
{  static boolean[][][] visited = new boolean[4][4][2];
 
   /* return the minimum "distance" from (3,3,0) to the goal state (0,0,R).
    Here "distance" is the number of river crossings.
    Print out the solution (in reverse order)
    */
   static int bfs()
   {
     Queue<State> q= new LinkedList<State>();
     State start = new State(3,3,0);
     q.add(start);
     while( q.peek() != null)  // (!q.isEmpty())
     { State next = q.poll();  // dequeue next
       //System.out.print("Dequeing "); next.display();
       if(next.m == 0 && next.c == 0 && next.b == 1)
          { // done!  BFS always finds the shortest
            // solution first.
            State x;
            int count = 0;
            for( x= next; x != null; x = x.pred)
               { x.display();
                 ++count;
               }
            return count -1;
          }
       // generate neighbors and enqueue
       // nonvisited neighbors
       int i,j;
       for(i=0;i<=2;i++) for(j=0;i+j<=2;j++)
       { if(i==0 && j == 0)
             continue;  // someone has to row
         State p = next.move(i,j);
         if(!p.legal())
            continue;
         if(visited[p.m][p.c][p.b])
            continue;
         visited[p.m][p.c][p.b] = true;
        // System.out.print("Enqueing "); p.display();
         q.add(p);
       }
    }  // end while
   System.out.println("You programmed it wrong!");
   // We would get here if there were no solution,
   // but we know that there IS a solution.
   return -1; // can't get here
 }  // end bfs
 
 
   /** Solve the missionaries and cannibals problem by depth-first search.
   * @return the number of river crossings required.
   * The solution itself can be reconstructed using the pred array.
   */
   public static void main(String args[])
   { // first initialize already and pred
     int ans = bfs();
     System.out.println("It required " + ans + " boat trips");
   }
}



	Prolog Code

% Main control block and printing

find :-
path([3,3,left],[0,0,right],[[3,3,left]],_).
output([]) :- nl, nl.
output([[A,B,String]|T]) :-
output(T),
write(B), write(" ~~ "), write(A), write(": "), write(String), nl.


% Base case

path([A,B,C],[A,B,C],_,MoveList):-
nl,nl,output(MoveList).


% Recursive call to solve the problem

path([A,B,C],[D,E,F],Traversed,Moves) :-
move([A,B,C],[I,J,K],Out),
legal([I,J,K]),  % Don"t use this move unless it"s safe.
not(member([I,J,K],Traversed)),
path([I,J,K],[D,E,F],[[I,J,K]|Traversed],[ [[I,J,K],[A,B,C],Out] | Moves ]).

% Move commands and descriptions of the move

move([A,B,left],[C,B,right],"One missionary crosses the river") :-
A > 0, C is A - 1.
move([A,B,left],[C,B,right],"Two missionaries cross the river") :-
A > 1, C is A - 2.
move([A,B,left],[C,D,right],"One missionary and One cannibal cross the river") :-
A > 0, B > 0, C is A - 1, D is B - 1.
move([A,B,left],[A,D,right],"One cannibal crosses the river") :-
B > 0, D is B - 1.
move([A,B,left],[A,D,right],"Two cannibals cross the river") :-
B > 1, D is B - 2.
move([A,B,right],[C,B,left],"One missionary returns from the other side") :-
A < 3, C is A + 1.
move([A,B,right],[C,B,left],"Two missionaries return from the other side") :-
A < 2, C is A + 2.
move([A,B,right],[C,D,left],"One missionary and One cannibal return from the other side") :-
A < 3, B < 3, C is A + 1, D is B + 1.
move([A,B,right],[A,D,left],"One cannibal returns from the other side") :-
B < 3, D is B + 1.
move([A,B,right],[A,D,left],"Two cannibals return from the other side") :-
B < 2, D is B + 2.

% Legal move definition where B is missionaries and A is cannibals:

legal([B,A,_]) :-	
(A =< B ; B = 0),
C is 3-A, D is 3-B,
(C =< D; D = 0).


	Output
26.	Water Jug Problem

	Problem Definition

	Algorithm

	Prolog Code
database
visited_state(integer,integer)

predicates

state(integer,integer)

clauses

state(2,0).

state(X,Y):- X < 4,
not(visited_state(4,Y)),
assert(visited_state(X,Y)),
write("Fill the 4-Gallon Jug: (",X,",",Y,") --> (", 4,",",Y,")\n"),
state(4,Y).


state(X,Y):- Y < 3,
not(visited_state(X,3)),
assert(visited_state(X,Y)),
write("Fill the 3-Gallon Jug: (", X,",",Y,") --> (", X,",",3,")\n"),
state(X,3).

state(X,Y):- X > 0,
not(visited_state(0,Y)),
assert(visited_state(X,Y)),
write("Empty the 4-Gallon jug on ground: (", X,",",Y,") --> (", 0,",",Y,")\n"),
state(0,Y).

state(X,Y):- Y > 0,
not(visited_state(X,0)),
assert(visited_state(X,0)),
write("Empty the 3-Gallon jug on ground: (", X,",",Y,") --> (", X,",",0,")\n"),
state(X,0).

state(X,Y):- X + Y >= 4,
Y > 0,
NEW_Y = Y - (4 - X),
not(visited_state(4,NEW_Y)),
assert(visited_state(X,Y)),
write("Pour water from 3-Gallon jug to 4-gallon until it is full: (", X,",",Y,") --> (", 4,",",NEW_Y,")\n"),
state(4,NEW_Y).

state(X,Y):- X + Y >=3,
X > 0,
NEW_X = X - (3 - Y),
not(visited_state(X,3)),
assert(visited_state(X,Y)),
write("Pour water from 4-Gallon jug to 3-gallon until it is full: (", X,",",Y,") --> (", NEW_X,",",3,")\n"),
state(NEW_X,3).

state(X,Y):- X + Y <=4,
Y > 0,
NEW_X = X + Y,
not(visited_state(NEW_X,0)),
assert(visited_state(X,Y)),
write("Pour all the water from 3-Gallon jug to 4-gallon: (", X,",",Y,") --> (", NEW_X,",",0,")\n"),
state(NEW_X,0).

state(X,Y):- X+Y<=3,
X > 0,
NEW_Y = X + Y,
not(visited_state(0,NEW_Y)),
assert(visited_state(X,Y)),
write("Pour all the water from 4-Gallon jug to 3-gallon: (", X,",",Y,") --> (", 0,",",NEW_Y,")\n"),
state(0,NEW_Y).

state(0,2):- not(visited_state(2,0)),
assert(visited_state(0,2)),
write("Pour 2 gallons from 3-Gallon jug to 4-gallon: (", 0,",",2,") --> (", 2,",",0,")\n"),
state(2,0).

state(2,Y):- not(visited_state(0,Y)),
assert(visited_state(2,Y)),
write("Empty 2 gallons from 4-Gallon jug on the ground: (", 2,",",Y,") --> (", 0,",",Y,")\n"),
state(0,Y).

	Output

27.	Quick Sort
	Problem Definition

	Algorithm


	Prolog Code

	
Domains
List=integer*

Predicates
partition(integer,list,list,list)
quicksort(list,list,list)

Clauses
partition(_, [ ], [ ], [ ]).

partition(X, [Y | Tail], [Y | Small], Large) :- 
		X > Y, 
		!, 
		partition(X, Tail, Small, Large).

partition(X, [Y | Tail], Small, [Y | Large]) :- 
		partition(X, Tail, Small, Large).

quicksort([X | L], Aux, Outlist):- 
	partition(X, L, Small, Large), 
	quicksort(Large, Aux, Local),

quicksort(Small, [X | Local], Outlist).

quicksort([ ], Any, Any).


 
28.	Insertion Sort
	Problem Definition
	Algorithm

	Prolog Code
domains
list=integer*

predicates
isort(list,list)
insert(integer,list,list)

clauses
isort([ ],[ ]).
isort([X|UnSorted],AllSorted) :- isort(UnSorted,Sorted),
                                 insert(X,Sorted,AllSorted).

insert(X,[ ],[X]).
insert(X,[Y|L],[X,Y|L]) :- X <= Y.
insert(X,[Y|L],[Y|IL]) :-  X > Y, insert(X,L,IL).

	Output


 

29.	Merge Sort
	Problem Definition
	Algorithm


	Prolog Code



domains
	list=integer*
predicates
	mergesort(list,list)
	split(list,list,list)
	merge(list,list,list)	
clauses
mergesort([],[]).    /* covers special case */
mergesort([A],[A]).
mergesort([A,B|R],S) :-  
   split([A,B|R],L1,L2),
   mergesort(L1,S1),
   mergesort(L2,S2),
   merge(S1,S2,S).

split([],[],[]).
split([A],[A],[]).
split([A,B|R],[A|Ra],[B|Rb]) :-  split(R,Ra,Rb).

merge(A,[],A).
merge([],B,B).
merge([A|Ra],[B|Rb],[A|M]) :-  A <= B, merge(Ra,[B|Rb],M).
merge([A|Ra],[B|Rb],[B|M]) :-  A > B,  merge([A|Ra],Rb,M).

	Output
 

