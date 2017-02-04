Note: Recursive may not be a good solution
```
class Solution {
public:
    vector<vector<int>> generate(int numRows) {
        vector<vector<int>> solu;
        for(int i = 1; i<= numRows; i++)
        {
            vector<int> temp(i,1);
            if (i > 2 )
            {
                for (int j = 1; j < i-1; j++)
                temp[j] = solu[i-2][j-1] + solu[i-2][j];
            }
            solu.push_back(temp);
        }
        return solu;
    }
};
```