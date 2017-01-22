Note: Take care of [1,1,1] and [1,1]
```
class Solution {
public:
    ListNode* deleteDuplicates(ListNode* head) {
        ListNode* root = head;
        if (!head) return NULL;
        int before = head->val;
        
        while(head && head->next){
            int temp = head->next->val;
            if (before==temp) {
                ListNode* xxg = head->next->next;
                delete head->next;
                head->next = xxg;
            }
            else{
               //else is extremely important; current listnode cannot be updated if remove happens
               before = temp;
               head = head->next;
            }
        }
        return root;
    }
};
```