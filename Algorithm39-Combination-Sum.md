```
class Solution {
public:
    vector<vector<int>> solu;
    vector<int> ans;
    vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
        if (candidates.empty()) return solu;
        sort(candidates.begin(),candidates.end());
        dfs(candidates,target,0);
        return solu;
    }
    void dfs(vector<int>& candidates, int target, int k){
        unsigned long len = candidates.size();
        if (target == 0){
            solu.push_back(ans);
        }
        if (target >0 ){
            for (int i = k; i < len; i++){
                ans.push_back(candidates[i]);
                dfs(candidates, target - candidates[i],i);
                ans.pop_back();
            }
        }
    }
};
```