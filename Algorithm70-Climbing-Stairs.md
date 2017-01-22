Note: an = an-1 + an-2; a1 = 1; a2 = 2; do not use recursive for time good
```
class Solution {
public:
    int climbStairs(int n) {
        int p = 1, q = 2;
        int ans = 0;
        if (n == 1) return 1;
        if (n == 2) return 2;
        
        while (n-- > 2){
            ans = p + q;
            p = q;
            q = ans;
        }
        return ans;
    }
};
```