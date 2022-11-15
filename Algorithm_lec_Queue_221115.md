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
```