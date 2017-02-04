Note: in-place required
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
    void flatten(TreeNode* root) {
        if (root)
        {
            TreeNode* link;
            if(root->left) 
            {
                flatten(root->left);
                if(root->right) flatten(root->right);
                link = root->left;
                while(link->right) link = link->right;
                link->right = root->right;
                root->right = root->left;
                root->left = NULL;
            }
            else if(root->right)
            {
                flatten(root->right);
            }
        }
    }
};
```