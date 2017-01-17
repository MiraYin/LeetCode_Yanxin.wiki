Welcome to the LeetCode_Yanxin wiki!
Caution: empty string; string with only one char; string without repeating!
```
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        int flag[128]={0};
        unsigned long len = s.length();
        if (len == 0) return 0;
        int maxlen=1;
        int pos=0;
        for (int i = 0;i<len;i++)
        {
            memset(flag,0,sizeof(flag));
            flag[(int)s[i]]=1;
            int j;
            for (j = i+1;j<len;j++)
            {
                if (flag[(int)s[j]]==1)
                {
                    if (j-i>maxlen)
                    {maxlen = j-i;pos = i;}
                    break;
                }
                else flag[(int)s[j]] = 1;
            }
            if (j == len && len-i>maxlen)
            {maxlen = (int)len -i;
             pos = i;}
        }
        return maxlen;
    }
};
```