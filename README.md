Delete the Middle Node of a Linked List
head = [1,3,4,7,1,2,6]
n=0
curr=head
while curr!=None:
    n+=1
    curr=curr.next
    k=0
    if n==1:
        return
        
     if n %2==0:
            k=(n+1)//2
        else:
            k=n//2
        curr=head
        for i in range(k-1):
            curr=curr.next
        curr.next=curr.next.next
        return head
