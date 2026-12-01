# SPEEDTEST - Rating 717

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-01T17:23:03.194Z  

```c_cpp
#include <bits/stdc++.h>

using namespace std;

int main() {
    // your code goes here
    int t;
    cin >> t;
    while (t--) {
        int x, y;
        cin >> x >> y;

        int floorX = (x - 1) / 10;
        int floorY = (y - 1) / 10;

        cout << abs(floorX - floorY) << "\n";


    }
    return 0;

}
```

---

[View on CodeChef](https://www.codechef.com/problems/SPEEDTEST)