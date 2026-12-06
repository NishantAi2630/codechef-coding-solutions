# POLYBAGS - Rating 735

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-06T06:24:25.169Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
    int t;
    cin >> t;
    while(t--){
        int a, b, c, d;
        cin >> a >> b >> c >> d;
        
        if((a+c==180) && (b+d == 180))
        {
            cout << "YES\n";
            
        }
        else {
            cout << "NO\n";
        }
    }
}

```

---

[View on CodeChef](https://www.codechef.com/problems/POLYBAGS)