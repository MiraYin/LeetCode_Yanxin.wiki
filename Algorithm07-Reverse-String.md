Note: be careful of overflow
```
class Solution {
public:
    int reverse(int x) {
        
        if (x==0) return 0;
        long ans = 0;
        bool negative = false;
        if (x < 0){
            negative = true;
            x = x * (-1);
        }
        while (x/10 != 0 )
        {
            ans = ans * 10 + (long)x%10;
            x = x/10;
        }
        ans = ans * 10 + (long)x;
        if (negative)
            ans = ans * -1;
        if (ans>INT_MAX || ans<INT_MIN)
        return 0;
        return (int)ans;
    }
};
```