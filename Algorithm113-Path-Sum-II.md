```
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode(int x) : val(x), left(NULL), right(NULL) {}
 * };
 */
class Solution {
public:
    vector<int> ans;
    vector<vector<int>> solution;
    vector<vector<int>> pathSum(TreeNode* root, int sum) {
        if (root) notejudge(root,sum); 
        return solution;
    }

    void notejudge(TreeNode* node, int sum){
        ans.push_back(node->val);
        if (!node->left && !node->right){
            if (node->val == sum ) 
                solution.push_back(ans);
        }
        if (node->left){
            notejudge(node->left,sum - (node->val));
        }
        if (node->right){
            notejudge(node->right,sum - (node->val));
        }
        ans.pop_back();
    }
};
```