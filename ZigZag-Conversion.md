E.g.

0              6       ->0+6=6

1         5            ->1+5=6

2    4                 ->2+4=6

3



```
class Solution {
public:
    string convert(string s, int numRows) {
        if(numRows==1) return s;//IMPORTANT! Or 2*numRows-2 = 0, causing runtime error!
        vector<string> ans(numRows);
        for(int i = 0; i < s.length(); i++){
            int k = i%(2*numRows-2);
            if(k < numRows)
                ans[k] += s[i];
            else
                ans[2*numRows-2-k] += s[i];
        }
        
        string zigzag;
        for (int i = 0; i < numRows; i++)
            zigzag += ans[i];
        return zigzag;
    }
};
```