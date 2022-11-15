```python

class circularqueue():
    def __init__(self, size = 5):
        self.queue = [None for i in range(size)]
        self.size = size
        self.front = 0
        self.rear = 0

    def is_empty(self):
        if self.rear == self.front:
            return True
        return False

    def is_full(self):
        if (self.rear+1) % self.size == self.front:
            return True
        return False

    def enqueue(self, data):
        if self.is_full():
            print("큐 포화상태")
            return
        self.rear = (self.rear+1) % self.size
        self.queue[self.rear] = data

    def dequeue(self):
        if self.is_empty():
            print("큐 공백상태")
            return
        self.front = (self.front+1) % self.size
        return self.queue[self.front]

    def printQueue(self):
        pos = self.front
        if self.is_empty():
            print("큐 공백상태")
        print('[', end='')
        while True:
            pos = (pos+1) % self.size
            print(self.queue[pos], end='  ')
            if pos == self.rear:
                break
        print(']')

'''~지난시간 되짚기~
스택 특징
후입선출
라스트 인 퍼스트 아웃
나중에 입력된 놈 먼저 내보내기
^^;

레디ㅣ큐
선입선출  fifo first in first out
먼저 들어온 놈 먼저 나가라
새로운 데이터는 뒤에서 삽입되고
맨 앞의 데이터가 삭제됨

큐의 전단과 후단으 관리하기 위한 2개의 변수 front, rear...
파이썬에서는 풀이라는게 의미가 없음
isfull 포화상태인지 아닌지.. 확인할 필요가 없다고

스택은 입구겸풀구 (한쪽 뚫려)
큐는 출구와 입구 (양쪽 뚫려)

버퍼: 임시 저장장치....

올바른 권장하지 않음...


원형 큐... 맨 마지막이 처음을 가리키도록
max_aueue_size 나머지 연산...(max가 8일때)
7 % 8 = 7
8 % 8 = 0
'''

```