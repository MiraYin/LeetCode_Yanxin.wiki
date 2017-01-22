Note: Take care: if (digits[n] >= 10) VS  if (digits[n] > 10)
```
class Solution {
public:
    vector<int> plusOne(vector<int>& digits) {
        unsigned long n = digits.size();
        int flag = 1;
        while (n-->0){
            digits[n] +=flag;
            flag = 0;
            if (digits[n] >= 10)
            {   digits[n] %= 10;
                flag = 1;
            }
        }
        if (flag==1)
            digits.insert(digits.begin(), 1);
        return digits;
    }
};

```