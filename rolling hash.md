https://leetcode.com/problems/minimum-number-of-string-groups-through-transformations/

rolling hash can be used to match substrings in a string in a sliding window fashion

the below code creates a doubled string (to iterate through circular rotations of a string) and creates a "unique" id for each string

```cpp
    int MOD = 1e9 + 7;
    int RADIX = 31;

    ll powr(ll b, ll e) {
        ll res = 1;
        while(e > 0) {
            if(e & 1) res = (res * b) % MOD;
            b = (b * b) % MOD;
            e >>= 1;
        }
        return res;
    }

    ll hash(string& s) {
        if(s.empty()) return 0;

        int n = s.length();
        string doubled = s + s;
        ll curr = 0;

		// calcualte hash of first n chars
        for(int i = 0; i < n; i++) {
            curr = (curr * RADIX + (doubled[i] - 'a')) % MOD;
        }

        ll minHash = curr;
        ll mul = powr(RADIX, n); // used to remove digit going out from window

        for(int i = 1; i < n; i++) {
            curr = (curr * RADIX) % MOD;
			
			// remove prev char from window
            ll sub = ((doubled[i - 1] - 'a') * mul) % MOD;
            curr = (curr - sub + MOD) % MOD;
			
			// add new char
            curr = (curr + (doubled[i + n - 1] - 'a')) % MOD;
            minHash = min(minHash, curr);
        }
        return minHash;
    }
```