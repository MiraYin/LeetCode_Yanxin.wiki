```
class Solution {
public:
    vector<int> getRow(int rowIndex) {
        rowIndex++;
        vector<int> solu(rowIndex,1);
        if (rowIndex > 2 ){
            for (int i = 3; i<=rowIndex; i++)
            {
                int cache = 1;
                for (int j = 1; j < i-1; j++)
                {
                    int temp = solu[j];
                    solu[j] = solu[j] + cache;
                    cache = temp;
                }
            }
        }
        return solu;
    }
};
```