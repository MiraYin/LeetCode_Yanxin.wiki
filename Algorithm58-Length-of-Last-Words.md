Note: Python version should be much simpler than C++; take care of "b   aa   "
```
class Solution {
public:
    int lengthOfLastWord(string s) {
        int cnt = 0, i = 0, last = 0;
        if (s.empty()) return 0;
        while(i<s.size()){
            if (s[i]==' ')
            {
                if (cnt > 0) last = cnt;
                cnt = -1;
            }
            cnt++;
            i++;
        }
        if (s[i-1] !=' ') last = cnt;
        return last;
    }
};

```