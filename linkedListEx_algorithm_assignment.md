```python
print("최사랑 21120067")
# 카톡 친구 자동 삽입하기
# 이름과 횟수를 입력하면 자동으로 위치를 찾아 삽입하는 프로그램
# 단순 연결리스트.. 노드활용
class Node:
    def __init__(self, name = None, count = None):
        self.name = name
        self.count = count
        self.link = None
class LinkedList:
    def __init__(self, name, count):
        self.head = Node(name, count)
    def print_all(self):
        current = self.head
        while current is not None:
            print("이름:", current.name, "횟수:", current.count)
            current = current.link
    def append(self, name, count):
        current = self.head
        while current.link is not None:
            current = current.link
        current.link = Node(name, count)
    def get_node(self, pos): #위치를 받았을 때 그 노드의 참조를 반환
        count = 0
        node = self.head
        while count < pos:
            count += 1
            node = node.link
        return node
    def add_node(self, pos, name, count):
        new_node = Node(name, count)
        if pos == 0: #맨 앞일 경우
            new_node.link = self.head
            self.head = new_node
            return
        node = self.get_node(pos-1) #pos값의 앞의 참조를 반환
        new_node.link = node.link
        node.link = new_node

## 기존 값 생성        
kakao_node = LinkedList('다현', 200)
kakao_node.append('정현', 150)
kakao_node.append('쯔위', 90) 

while True:
    name = input("추가할 친구 --> ")
    if name == 'EXIT' or name == 'exit':
        break
    count = int(input("카톡 횟수 --> "))
    #위치 값으로 접근
    pos = 0
    #크기 비교할 값.. 참조할 노드 생성
    pre_node = kakao_node.get_node(pos) #현재 pre_node에는 kakao_node의 첫번째 노드가 들어있음
    while count < pre_node.count: #입력된 값(카톡 횟수)과 첫번째 노드의 값 부터 비교.. 작으면 뒤로 갈 수 있게 로직구성
        pos += 1 #차례대로 비교할 수 있게 포지션 값을 올림
        if pre_node.link is None: # 만약 뒤에 더이상 값이 없으면 멈추게하기(이렇게 처리 안하면 오류가 남)
            break
        pre_node = kakao_node.get_node(pos) #두번째 노드로 옮겨서 계속 비교~
    kakao_node.add_node(pos, name, count) # 빠져 나오면 현재 pos값에 추가해서 출력.. (제일 큰 값이라면 while문을 돌지 않고 0값에 추가)
    kakao_node.print_all()
```

