VS 104 maximal depth of binary tree:
```
class Solution {
public:
    int maxDepth(TreeNode* root) {
        if(!root)
            return 0;
        return 1+max(maxDepth(root->left),maxDepth(root->right));
    }
};
```
in Maximal depth: the maximal depth must be leaf, so can be simplified like this. However in Minimal depth, the minDepth = 0, when a non-leaf node lack one side son, which cannot be counted as leaf but contribute as minDepth = 0, leading to wrong answer. In minimal depth, we wanna make sure that we exclude case above.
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
    int minDepth(TreeNode* root) {
        if(!root)//root==NULL
            return 0;
        if(!root->left&&!root->right)
            return 1;
        if(root->left&&root->right)
            return 1+min(minDepth(root->left),minDepth(root->right));
        if(root->left)
            return 1+minDepth(root->left);
        if(root->right)
            return 1+minDepth(root->right);
    }
};
```