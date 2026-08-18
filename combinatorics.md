# Pascal's Triangle

```cpp
 ll C[66][66];

for(int n = 0; n < 66; n++) {
	C[n][0] = C[n][n] = 1;
	for(int r = 1; r < n; r++) {
		C[n][r] = C[n-1][r] + C[n-1][r-1];
	}
}
```

# Permutation Stuff

[Leetcode 3518](https://leetcode.com/problems/smallest-palindromic-rearrangement-ii/)

good question for learning kth permutation, how to handle factorial overflows in this case



largest nCr is at (n, n/2), upto around 66 then long long overflows
so not viable when n > 60

for calculating nCr, use this function

```cpp
ll comb(int n, int r) {
	r = min(r, n - r) // nCr = nCn-r
	ll res = 1;
	
	for(int i = 0; i <= r; i++) {
		res = res * (n - r + i) / i;
	}
	
	return res;
}
```

this is based on 

![[Pasted image 20260819021911.png]]

![[Pasted image 20260819022332.png]]

![[Pasted image 20260819022420.png]]

that's why every iteration, res remains an integer value

another useful insight: 

![[Pasted image 20260819023247.png]]