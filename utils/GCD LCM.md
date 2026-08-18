```
int gcd (int a, int b) {
    return b ? gcd (b, a % b) : a;
}
```

```
int lcm (int a, int b) {
    return a / gcd(a, b) * b;
}
```

```
int gcd (int a, int b) {
    while (b) {
        a %= b;
        swap(a, b);
    }
    return a;
}
```
