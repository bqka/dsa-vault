	https://codeforces.com/problemset/problem/2253/C

figured out what was needed, but broke the constraint given in the question
since x < n is possible, we are limited to taking min(n, x) elements from `a`

we needed top n+m-1 distinct elements, but at max min(n, x) from `a` and min(m, y) from `b`
common elements are an issue
separating them was an insight i couldn't see

	create a pool of elements and then take top n+m-1
this pool is created with the restriction on x and y in mind