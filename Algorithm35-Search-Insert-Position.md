```
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        if(nums.empty()) return 0;
        unsigned long len = nums.size();
        for (int i = 0; i<len; i++){
            if(nums[i] == target) return i;
            if(nums[i] > target) return i;
        }
        return (int)len;
    }
};
```