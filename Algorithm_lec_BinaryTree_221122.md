```python
class Node:
    def __init__(self,value):
        self.key = value
        self.left = None
        self.right = None

def preorder(root):
    if root is not None:
        print(root.key)
        preorder(root.left)
        preorder(root.right)

def inorder(root):
    if root is not None:
        inorder(root.left)
        print(root.key)        
        inorder(root.right)

def postorder(root):
    if root is not None:
        postorder(root.left)
        postorder(root.right)
        print(root.key)
   
n1 = Node('1')
n2 = Node('2')
n3 = Node('3')
n4 = Node('4')
n5 = Node('5')
n6 = Node('6')
n7 = Node('7')
n8 = Node('8')
n9 = Node('9')
n10 = Node('10')
n11 = Node('11')

n6.left = n4
n6.right = n9
n4.left = n2
n4.right = n5
n2.left = n1
n2.right = n3
n9.left = n7
n9.right = n10
n10.left = n8
n10.right = n11

print('-- 전위 순회결과 --')
preorder(n6)
print('-- 중위 순회결과 --')
inorder(n6)
print('-- 후위 순회결과 --')
postorder(n6)

```