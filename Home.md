print("------------------------Select menu--------------------\n")
print("0. Read data files\n")
print("1. display statistics\n")
print("2. Top 5 most tweeted words\n")
print("3. Top 5 most tweeted users\n")
print("4. Find users who tweeted a word (e.g., ’연세대’)\n")
print("5. Find all people who are friends of the above users\n")
print("6. Delete all mentions of a word\n")
print("7. Delete all users who mentioned a word\n")
print("8. Find strongly connected components\n")
print("9. Find shortest path from a given user\n")
print("99. Quit")




# 0. Read data files

def Read():
    f = open("user.txt", 'r')
    lines = f.readlines()
    n = len(lines)
    i = n/4
    print("Total users:", i)
    f.close

    f = open("friend.txt", 'r')
    lines = f.readlines()
    n = len(lines)
    j = n/3
    print("Total friendship records:", j)
    f.close

    f = open("word.txt", 'r', encoding = 'utf8')
    lines = f.readlines()
    n = len(lines)
    k = n/4
    print("Total Tweets:", k)
    f.close




# 1. display statics

def Display():

# Average number of friends: xxx

    with open('user.txt','r') as f:
        f = open("user.txt", 'r')
        lines = f.readlines()
        n = len(lines)
        i = n/4
        f.close


    with open('friend.txt','r') as f:
        lines = f.readlines()
        n = len(lines)
        j = n/6
        j = j / i
        print("Average Friends:", j)


# Minimum friends: xxx

    with open('friend.txt','r') as f:
        lines = f.readlines()
        # make lines[]

    
        j = 0
        line_user = []
        while j < len(lines):
            line_user.append(lines[j])
            j = j+ 3
        # list for id



        i = 0
        j = 0
        min1 = 1E10
        while i < len(line_user) - 1:
            key = line_user[i]
            i = i+1
            if line_user[i] == key:
                j = j + 1
    
            else:
                if j < min1:
                    min1 = j
                    minimum = line_user[i-1]
                    j=0
                    
                else:
                    j = 0
                    
                       
        print("Minimum number of Friends:", min1)
        f.close



# Maximum number of friends: xxx


    with open('friend.txt','r') as f:
        lines = f.readlines()
        # make lines[]

    
        j = 0
        line_user = []
        while j < len(lines):
            line_user.append(lines[j])
            j = j+ 3
        # list for id



        i = 0
        j = 0
        max1 = 0
        while i < len(line_user) - 1:
            key = line_user[i]
            i = i+1
            if line_user[i] == key:
                j = j + 1

            else:
                if j > max1:
                    max1 = j
                    maximum = line_user[i-1]
                    j=0
                    
                else:
                    j = 0
                
                       
        print("Maximum number of friends:", max1)
        f.close



    # Average tweets per user: xxx
    
        f = open("user.txt", 'r')
        lines = f.readlines()
        n = len(lines)
        i = n/4
        f.close
    
        
        f = open("word.txt", 'r', encoding = 'utf8')
        lines = f.readlines()
        n = len(lines)
        j = n/4
        j = j / i
        print("Average Tweets:", j)
        f.close


# Minium tweets per user: xxx

    with open('word.txt','r', encoding = 'utf8') as f:
        lines = f.readlines()
        # make lines[]

    
        j = 0
        line_user = []
        while j < len(lines):
            line_user.append(lines[j])
            j = j+ 4
        # list for id



        i = 0
        j = 0
        min1 = 1E10
        while i < len(line_user) - 1:
            key = line_user[i]
            i = i+1
            if line_user[i] == key:
                j = j + 1

            else:
                if j < min1:
                    min1 = j
                    minimum = line_user[i-1]
                    j=0
                
                else:
                    j = 0
                
                       
        print("Minimum tweets per user:", min1)
        f.close




# Maximum tweets per user: xxx


    with open('word.txt','r', encoding = 'utf8') as f:
        lines = f.readlines()
        # make lines[]
    
        
        j = 0
        line_user = []
        while j < len(lines):
            line_user.append(lines[j])
            j = j+ 4
        # list for id



        i = 0
        j = 0
        max1 = 0
        while i < len(line_user) - 1:
            key = line_user[i]
            i = i+1
            if line_user[i] == key:
                j = j + 1

            else:
                if j > max1:
                    max1 = j
                    maximum = line_user[i-1]
                    j=0
                
                else:
                    j = 0
                
                       
        print("Maximum tweets per user:", max1)
        f.close



# 2. Top 5 most tweeted words

def TopWord():
    with open('word.txt','r', encoding = 'utf8') as f:
        lines = f.readlines()
        j = 2
        Newline_id = []
        while j < len(lines):
            Newline_id.append(lines[j])
            j = j+ 4
            
    word_dict_id = {}
    for i in Newline_id:
        if i not in word_dict_id: #단어가 사전안에 없다. 즉 처음 본 단어다 싶으면
            word_dict_id[i]=1 #단어 갯수를 한개로 만듬.
        else: word_dict_id[i] += 1 #단어가 사전안에 있다면 갯수를 한개 늘려줌.
    sort = sorted(word_dict_id.items(),key = lambda x:x[1], reverse=True) #사전을 두번째 인자(x[1]), 즉 단어갯수를 기준으로 정렬하는데 큰 순서부터 작은 순서로(reverse=True) 정렬함.

    k=0
    p=1
    while k < 5:
        print("Top", p, ":",sort[k])
        k = k + 1
        p = p + 1



    
# 3. Top 5 most tweeted users

def TopUser():
    with open('word.txt','r', encoding = 'utf8') as f:
        lines = f.readlines()
        j = 0
        Newline_id = []
        while j < len(lines):
            Newline_id.append(lines[j])
            j = j+ 4
            
    word_dict_id = {}
    for i in Newline_id:
        if i not in word_dict_id:
            word_dict_id[i]=1
        else: word_dict_id[i] += 1
    sort = sorted(word_dict_id.items(),key = lambda x:x[1], reverse=True) 

    k=0
    p=1
    while k < 5:
        print("Top", p, ":",sort[k])
        k = k + 1
        p = p + 1



#4. Find users who tweeted a word (e.g., ’연세대’)
        
def Find():
    print("what word?")
    name = input()

    with open('word.txt','r', encoding = 'utf8') as f:
        lines = f.readlines()
        # make lines[]
        
        i = 2
        line_word = []
        while i < len(lines):
            line_word.append(lines[i])
            i = i+ 4
        # list for word
        
        j = 0
        line_id = []
        while j < len(lines):
            line_id.append(lines[j])
            j = j+ 4
        # list for id


        x = 0
        line5 = [] # for 5'th algorithm
        while x < len(line_word):
            if line_word[x] == name + '\n':
                line5.append(line_id[x])
                print(line_id[x])
            x = x+1
        #result



#5. Find all people who are friends of the above users

def F_above():
    with open('friend.txt','r') as f:
        lines = f.readlines()
        # make lines[]
        
        i = 1
        line_friend = []
        while i < len(lines):
            line_friend.append(lines[i])
            i = i+ 3
        # list for word
        
        j = 0
        line_user = []
        while j < len(lines):
            line_user.append(lines[j])
            j = j+ 3
        # list for id

        x = 0
        k = 0
        while x < len(line5):
            while k < len(line_user):
                if line5[x] == line_user[k]:
                    print(line_friend[k])
                k = k + 1
            x = x + 1
        #result



# 6. Delete all mentions of a word

def DeleteMention():
    print("what word?")
    name = input()

    with open('word.txt','r', encoding = 'utf8') as f:
        lines = f.readlines()
        # make lines[]
        
        i = 2
        line_word = []
        while i < len(lines):
            line_word.append(lines[i])
            i = i+ 4
        # list for word


        x = 0
        while x < len(line_word):
            y = 4*x
            if line_word[x] == name + '\n':
                lines[y+2] = None
                lines[y+1] = None
                lines[y] = None
            x = x+1
        #result

    with open('word.txt','w', encoding = 'utf8') as f:
        i = 0
        while i < len(lines):
            print(lines[i])
            i = i + 1






# 7. Delete all users who mentioned a word

def DeleteUser():

    print("what word?")
    name = input()

    with open('word.txt','r', encoding = 'utf8') as f:
        lines = f.readlines()
        # make lines[]
        
        i = 2
        line_word = []
        while i < len(lines):
            line_word.append(lines[i])
            i = i+ 4
        # list for word
        
        j = 0
        line_id = []
        while j < len(lines):
            line_id.append(lines[j])
            j = j+ 4
        # list for id


        x = 0
        line5 = [] # for 5'th algorithm
        while x < len(line_word):
            if line_word[x] == name + '\n':
                line5.append(line_id[x])
            x = x+1

        #make line5


        x = 0
        while x < len(line5):
            y = 0
            while y < len(lines):
                if line5[x] == lines[y]:
                    lines[y+2] = None
                    lines[y+1] = None
                    lines[y] = None
                y = y+4
            x = x+1
            
        #editing lines[]


    with open('word.txt','w', encoding = 'utf8') as f:
        i = 0
        while i < len(lines):
            print(lines[i])
            i = i + 1


        #result : editing word.txt



    with open('friend.txt','r') as f:
        lines = f.readlines()


        x = 0
        while x < len(line5):
            y = 0
            while y < len(lines):
                if line5[x] == lines[y]:
                    lines[y+1] = None
                    lines[y] = None
                y = y+3
            x = x+1

    # deleting friend of target user


    with open('friend.txt','w') as f:
        i = 0
        while i < len(lines):
            print(lines[i])
            i = i + 1


        #result : editing friend.txt



# 8. Find strongly connected components

# failed to make
"""
WHITE = 0
GRAY = 1
BLACK = 2

class Adj:
    def __init__(self):
        self.n = 0
        self.next = None

class Vertex:
    def __init__(self, name):
        self.color = WHITE
        self.parent = -1
        self.name = name
        self.n = 0
        self.first = None
    def add(self, v):
        a = Adj()
        a.n = v.n
        a.next = self.first
        self.first = a
    def copy(self, other):
        self.color = other.color
        self.parent = other.parent
        self.name = other.name
        self.n = other.n
        self.first = other.first

class DFSVertex(Vertex):
    def __init__(self, name):
        super().__init__(name)
        self.d = 0
        self.f = 0
    def copy(self, other):
        super().copy(other)
        self.d = other.d
        self.f = other.f

class Queue:
    def __init__(self):
        self.front = 0
        self.rear = 0
        self.sz = 0
        self.buf = []
    def create_queue(self,sz):
        self.sz = sz
        self.buf = list(range(sz))  # malloc(sizeof(int)*sz)
    def enqueue(self,val):
        self.buf[self.rear] = val
        self.rear = (self.rear + 1) % self.sz
    def dequeue(self):
        res = self.buf[self.front]
        self.front = (self.front + 1) % self.sz
        return res
    def is_empty(self):
        return self.front == self.rear

def print_vertex(vertices,n):
    print (vertices[n].name, end=' ')
    print (vertices[n].color, end=' ')
    print (vertices[n].parent, end=' ')
    print (vertices[n].d, end=':')
    p = vertices[n].first
    while p:
        print (vertices[p.n].name, end = ' ')
        p = p.next
    print('')

def g_transpose(vertices, vertices1):
    for i in range(len(vertices1)):
        vertices1[i].first = None
    for v in vertices:
        p = v.first
        while p:
            vertices1[p.n].add(v)
            p = p.next

class DepthFirstSearch:
    def __init__(self):
        self.time = 0;
        self.vertices = None
    def set_vertices(self,vertices):
        self.vertices = vertices
        for i in range(len(self.vertices)):
            self.vertices[i].n = i
    def dfs(self):
        for u in self.vertices:
            u.color = WHITE
            u.parent = -1
        self.time = 0
        for u in self.vertices:
            if u.color == WHITE:
                self.dfs_visit(u)
    def dfs_visit(self, u):
        self.time = self.time + 1
        u.d = self.time
        u.color = GRAY
        v = u.first
        while v:
            if self.vertices[v.n].color == WHITE:
                self.vertices[v.n].parent = u.n
                self.dfs_visit(self.vertices[v.n])
            v = v.next;
        u.color = BLACK
        self.time = self.time + 1
        u.f = self.time

    def print_scc(self, u):
        print(u.name, end=" ")
        vset = self.vertices
        if u.parent >= 0:
            self.print_scc(vset[u.parent])
        
    def scc_find(self, u):
        u.color = GRAY
        v = u.first
        found = False
        while v:
            if self.vertices[v.n].color == WHITE:
                found = True
                self.vertices[v.n].parent = u.n
                self.scc_find(self.vertices[v.n])
            v = v.next;
        if not found:
            print("SCC:", end=" ")
            self.print_scc(u)
            print ("")
        u.color = BLACK
        
    def print_vertex(self,n):
        print (self.vertices[n].name, end=' ')
        print (self.vertices[n].color, end=' ')
        print (self.vertices[n].parent, end=' ')
        print (self.vertices[n].d, end=' ')
        print (self.vertices[n].f, end=':')
        p = self.vertices[n].first
        while p:
            print (self.vertices[p.n].name, end = ' ')
            p = p.next
        print('')
    def print_vertices(self):
        for i in range(len(self.vertices)):
            self.print_vertex(i)
    def transpose(self):
        vertices1 = []
        for v in self.vertices:
            v1 = DFSVertex(v.name)
            v1.copy(v)
            vertices1.append(v1)
        g_transpose(self.vertices,vertices1)
        self.set_vertices(vertices1)

    def left(self,n):
        return 2*n+1

    def right(self,n):
        return 2*n+2

    def heapify(self,A,i,heapsize):
        vset = self.vertices
        l = self.left(i)
        r = self.right(i)
        if l < heapsize and vset[A[l]].f < vset[A[i]].f:
            largest = l
        else:
            largest = i
        if r < heapsize and vset[A[r]].f < vset[A[largest]].f:
            largest = r
        if largest != i:
            A[i],A[largest] = A[largest],A[i]
            self.heapify(A,largest,heapsize)

    def buildheap(self,A):
        for i in range(len(A)//2 + 1,0,-1):
            self.heapify(A,i-1,len(A))

    def heapsort(self,A):
        self.buildheap(A)
        for i in range(len(A),1,-1):
            A[i-1],A[0] = A[0],A[i-1]
            self.heapify(A,0,i - 1)
        
    def sort_by_f(self):
        vset = self.vertices
        sorted_indices = list(range(len(vset)))
        self.heapsort(sorted_indices)
        return sorted_indices
    
    def scc(self):
        self.dfs()
        self.print_vertices()
        self.transpose()
        sorted = self.sort_by_f()
        vset = self.vertices
        for v in vset:
            v.color = WHITE
            v.parent = -1
        for n in sorted:
            if self.vertices[n].color == WHITE:
                self.scc_find(vset[n])

def SCC1():
    with open('friend.txt','r') as f:
        p = 0
        lines = f.readlines()
        while p < len(lines)/4:
            lines[p] = DFSVertex(lines[p])
            p = p+3
        DFS = DepthFirstSearch()
        DFS.set_vertices(lines[p])
        while i < len(lines):
            lines[p].add[p+1]
            p = p+3

    DFS.scc()
    DFS.print_vertices()


SCC1()
"""


# 9. Find shortest path from a given user

# 99. Quit

button = -1
while button != 99:
   button = input()
   button = int(button)

   if button == 0:
       Read()
   if button == 1:
       Display()
   if button == 2:
       TopWord()
   if button == 3:
       TopUser()
   if button == 4:
       Find()
   if button == 5:
       F_above()   
   if button == 6:
       DeleteMention()
   if button == 7:
       DeleteUser()

