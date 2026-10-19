# 0/1 Knapsack

element can only be taken once

core transition
```cpp
vector<vector<int>> dp(n + 1, vector<int>(target + 1, 0));

for (int i = 1; i <= n; i++) {
    int wt = weights[i - 1], val = values[i - 1];
    for (int w = 0; w <= target; w++) {
        dp[i][w] = dp[i - 1][w]; // Don't pick
        if (w - wt >= 0) {
            // Note dp[i - 1]: Cannot Reuse current item
            dp[i][w] = max(dp[i][w], val + dp[i - 1][w - wt]);
        }
    }
}
int ans = dp[n][W];
```

since it only depends on i-1, we can reduce to 1d dp

```cpp
vector<int> dp(target + 1, 0);

for (int i = 1; i <= n; i++) {
    int wt = weights[i - 1], val = values[i - 1];
    // Loop BACKWARDS so dp[w - wt] still holds the value from the previous item
	// which means dp[i-1]
    for (int w = target; w >= wt; w--) {
        dp[w] = max(dp[w], val + dp[w - wt]);
    }
}
int ans = dp[W];
```

# Unbounded Knapsack

```cpp
vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));

for (int i = 1; i <= n; i++) {
    int wt = weights[i - 1], val = values[i - 1];
    for (int w = 0; w <= W; w++) {
        dp[i][w] = dp[i - 1][w]; // Don't pick
        if (w >= wt) {
            // Note dp[i]: stays on the CURRENT row (can reuse current item)
            dp[i][w] = max(dp[i][w], val + dp[i][w - wt]);
        }
    }
}
int ans = dp[n][W];
```

this can also be reduced to 1d dp, but the loop direction changes

```cpp
vector<int> dp(W + 1, 0);

for (int i = 1; i <= n; i++) {
    int wt = weights[i - 1], val = values[i - 1];
    // Loop FORWARDS so updated dp[w - wt] cascades within the same item loop
    for (int w = wt; w <= W; w++) {
        dp[w] = max(dp[w], val + dp[w - wt]);
    }
}
int ans = dp[W];
```

The main difference between the loop direction is the value a state represents

**For backward loop:** A state $\text{dp}[w - \text{wt}]$ represents the answer from the **previous iteration (before considering the current item)**. It reads untouched data, ensuring the current item is used **at most once** ($0/1$ Knapsack).

**For forward loop:** A state $\text{dp}[w - \text{wt}]$ represents the answer from the **current iteration (already updated with the current item)**. It reads newly computed data, allowing the current item to be reused **infinitely many times** (Unbounded Knapsack).

- **When $w$ goes $2 \to 6$ (Forward):**
    
    $w = 2$ is processed **first**. When the loop later arrives at $w = 4$, $\text{dp}[2]$ has _already_ been updated using the current item. Reading $\text{dp}[2]$ means: "Take the state that already used this item, and use the item _again_." That is the **cascade** (Unbounded Knapsack).
    
- **When $w$ goes $6 \to 2$ (Backward):**
    
    $w = 4$ is processed **before** $w = 2$. When computing $\text{dp}[4]$, the loop hasn't even reached $w = 2$ yet! So $\text{dp}[2]$ still holds whatever value it had from the **previous items**. Reading it means: "Take a state that has _never seen_ this current item, and add this item once." That prevents reuse (0/1 Knapsack).