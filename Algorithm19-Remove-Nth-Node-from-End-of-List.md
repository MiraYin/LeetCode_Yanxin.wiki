Note:
```
/** 
//Definition for singly-linked list.
struct ListNode {
    int val;
    ListNode *next;
    ListNode(int x) : val(x), next(NULL) {}
};**/

class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int n) {
        ListNode* root = head;
        if (!root) return NULL;
        int cnt = 1;
        
        while (head->next)
        {
            head = head->next;
            cnt++;
        }
        head = root;
        
        if (cnt == n){
            return root->next;
        }
        
        for (int i = 0;i < cnt-n-1;i++)
        {
            head = head->next;
        }
        ListNode* xxg = head->next->next;
        delete head->next;
        head->next = xxg;
        return root;
    }
};
```