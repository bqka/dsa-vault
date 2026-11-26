	https://codeforces.com/problemset/problem/2233/C

define $bal = pref_{open} - pref_{close}$

the index i where balance is minimum $bal_i$, all opening brackets to the left will be matched, to the right of it, all closing brackets will be matched

	https://codeforces.com/problemset/problem/2247/D1

if i want to swap 2 indexes, i and j (i < j) we would need xor = i ^ j

the msb of this xor is the highest power of 2 which would need to be flipped in the index i, so the value k cannot be less than this, this gives us a bound k >= 2^b
now if u chose a value 2^p, then u can swap in blocks like 0, 2^p-1; p, 2^(p+1)-1, ...

if i chose a power 2^p, i can swap elements which differ only in bits lower than p "freely", and those that differ in bit p, with xor at max 2^p

the msb that is set, means that i need to swap elements i from its block to the block of element j, for k to be minimal, i choose it to be the lower bound k = 2^b

as to why this would always work, 
![[Pasted image 20261024001907.png]]

now if the twin is out of bounds, i can just swap inside the window with an element whose twin is inside bounds