```python
class Node:
    def __init__(self, val, name):
        self.ranking = val
        self.gameName = name
        self.left = None
        self.right = None

class BinarySearchTree:
    def __init__(self):
        self.root = None

    def inorder(self, current):
        if current is not None:
            self.inorder(current.left)
            print('{', current.ranking, ',', current.gameName, '}')
            self.inorder(current.right)

    def BST_search(self, key):
        current = self.root
        while current is not None:
            if current.ranking == key:
                return current
            elif current.ranking < key:
                current = current.right
            else:
                current = current.left
        return None

    def BST_insert(self, new_node):
        current = self.root
        if current == None:
            self.root = new_node #Node(new_node.ranking, new_node.gameName)
            return
        while True:
            if current.ranking == new_node.ranking :
                print('동일한 값이 있습니당.')
                return
            elif current.ranking < new_node.ranking:
                if current.right != None:
                    current = current.right
                else:
                    current.right = new_node
                    break
            else:
                if current.left != None:
                    current = current.left
                else:
                    current.left = new_node
                    break
                
'''
n1 = Node(5, 'FIFA')
n2 = Node(1, '롤')
n3 = Node(9, '옵치')
n4 = Node(7, '배그')
n5 = Node(6, '서든')
n1.left = n2
n1.right = n3
n3.left = n4
n4.left = n5

myonline = BinarySearchTree()
myonline.root = n1
myonline.inorder(myonline.root)

result = myonline.BST_search(5)
if result is not None:
    print('## 검색 결과: {', result.ranking, ',',result.gameName, '}')
else:
    print('검색결과없음')
'''
```
