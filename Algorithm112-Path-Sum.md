Note: take care of empty tree!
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
    bool hasPathSum(TreeNode* root, int sum) {
        if (!root) return false; 
        return notejudge(root,sum);
    }
    bool notejudge(TreeNode* node, int sum){
        if (!node->left && !node->right){
            if (node->val == sum ) return true;
            else return false;
        }
        if (node->left && !node->right){
            return notejudge(node->left,sum - (node->val));
        }
        if (node->right && !node->left){
            return notejudge(node->right,sum - (node->val));
        }
        return (notejudge(node->left,sum - (node->val)) || notejudge(node->right,sum - (node->val)));
    }
};
```