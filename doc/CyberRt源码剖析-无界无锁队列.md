***

## 1.源码

在`cyber/base/unbounded_queue.h`中实现了一个无界无锁队列的模板类，通过c++提供的原子操作来确保线程安全，代码如下：

```c++
template <typename T>
class UnboundedQueue {
 public:
  UnboundedQueue() { Reset(); }
  UnboundedQueue& operator=(const UnboundedQueue& other) = delete;
  UnboundedQueue(const UnboundedQueue& other) = delete;

  ~UnboundedQueue() { Destroy(); }

  void Clear() {
    Destroy();
    Reset();
  }

  void Enqueue(const T& element) {
    auto node = new Node();
    node->data = element;
    Node* old_tail = tail_.load();

    while (true) {
      if (tail_.compare_exchange_strong(old_tail, node)) {
        old_tail->next = node;
        old_tail->release();
        size_.fetch_add(1);
        break;
      }
    }
  }

  bool Dequeue(T* element) {
    Node* old_head = head_.load();
    Node* head_next = nullptr;
    do {
      head_next = old_head->next;

      if (head_next == nullptr) {
        return false;
      }
    } while (!head_.compare_exchange_strong(old_head, head_next));
    *element = head_next->data;
    size_.fetch_sub(1);
    old_head->release();
    return true;
  }

  size_t Size() { return size_.load(); }

  bool Empty() { return size_.load() == 0; }

 private:
  struct Node {
    T data;
    std::atomic<uint32_t> ref_count;
    Node* next = nullptr;
    Node() { ref_count.store(2); }
    void release() {
      ref_count.fetch_sub(1);
      if (ref_count.load() == 0) {
        delete this;
      }
    }
  };

  void Reset() {
    auto node = new Node();
    head_.store(node);
    tail_.store(node);
    size_.store(0);
  }

  void Destroy() {
    auto ite = head_.load();
    Node* tmp = nullptr;
    while (ite != nullptr) {
      tmp = ite->next;
      delete ite;
      ite = tmp;
    }
  }

  std::atomic<Node*> head_;
  std::atomic<Node*> tail_;
  std::atomic<size_t> size_;
};
```

## 2.无界无锁队列的实现

队列（queue）是只允许在一端进行插入操作，在另一端进行删除操作的线性表，简称“队”。队列是一种先进先出（First In First Out）的线性表，简称FIFO。允许插入的一端称为队尾（rear），允许删除的一端称为队头(front)。向队列中插入新的数据元素称为入队，新入队的元素就成为了队列的队尾元素。从队列中删除队头元素称为出队，其后继元素成为新的队头元素。

![](images/cf9357eb-641a-4ac6-8e1c-8e8dbf6a02ed.png)

在cyberrt中是采用链式结构来实现的，通过链表来进行维护，看上面的代码，先看`Node`的组成：

![](images/99321a77-40ae-4324-936f-e73b6a0c2d18.png)

`Node`中的成员包含一个模板类的数据`data`,一个指向下一个节点的指针和一个用于引用计数的`count`值,`release`函数用于释放此节点。

`UnboundedQueue`内部有三个成员，它的构造函数如下：

```c++
UnboundedQueue() { Reset(); }
  void Reset() {
    auto node = new Node();
    head_.store(node);
    tail_.store(node);
    size_.store(0);
  }
  std::atomic<Node*> head_;
  std::atomic<Node*> tail_;
  std::atomic<size_t> size_;
```

`head_`即是队列的头节点指针，`tail_`是队列的尾节点指针，`size_`是节点的个数，这三个变量都是原子类型，保证了在多线程时操作这三个变量时都是线程安全的。

当`UnboundedQueue`创建时会去调用`Reset()`函数，`Reset()`函数会去`new`一个`Node`对象，在`Node`的构造函数中会将`ref_count`的值设置为2，因为在队列初始化时头指针和尾指针都指向了同一个节点，所以`ref_count=2`

![](images/959d78a4-83aa-4da6-83e7-ff4cf6aad0d4.png)

再来看像队列添加元素的函数`void Enqueue(const T& element)`，

```c++
  void Enqueue(const T& element) {
    auto node = new Node();
    node->data = element;
    Node* old_tail = tail_.load();

    while (true) {
      if (tail_.compare_exchange_strong(old_tail, node)) {
        old_tail->next = node;
        old_tail->release();
        size_.fetch_add(1);
        break;
      }
    }
  }
```

首先同样会新建一个`Node`，然后对新建的`Node`的`data`赋值，我们知道向队列插入元素是在尾部添加，这里使用了一个`compare_exchange_strong`函数来将`tail`与`old_tail`进行比较，如果是同一个则将tail的替换成新建的这个node，然后现在队列的尾部指针就是新建这个`node`了,这个`compare_exchange_strong`写的非常巧妙，如果没有发生多线程竞争的话，`compare_exchange_strong`返回true ,意味着循环一次就结束，`tail_`的值被设为了`node`。因为`compare_exchange_strong`是线程安全的。

![](images/37eada58-e401-4892-9a94-c7e53c5942e0.png)

可以看见当尾插一个新的节点后上一个节点的引用计数就变成了1，因为调用了`release()`函数，`release()`中会对节点引用计数减一，同时如果此节点的引用计数变成了0则销毁此节点释放内存

```c++
    void release() {
      ref_count.fetch_sub(1);
      if (ref_count.load() == 0) {
        delete this;
      }
    }
```

队列的整体结构如下：尾部节点的引用计数始终是2，链表里面所有成员的引用计数都是1。

![](images/dd7e0f2f-0269-4825-838b-dd73c78cddac.png)

然后来看从队列中取出数据的函数，取出数据时就是从头部取了。

```c++
  bool Dequeue(T* element) {
    Node* old_head = head_.load();
    Node* head_next = nullptr;
    do {
      head_next = old_head->next;

      if (head_next == nullptr) {
        return false;
      }
    } while (!head_.compare_exchange_strong(old_head, head_next));
    *element = head_next->data;
    size_.fetch_sub(1);
    old_head->release();
    return true;
  }
```

逻辑很简单，就是将之前的头指针指向第二个节点，同样使用了`compare_exchange_strong`来保证线程安全，取出数据后之前的头节点就没用了因此调用`release()`函数去删除这个节点。

然后最后是队列的销毁函数，这个函数就比较简单了：

```c++
  void Destroy() {
    auto ite = head_.load();
    Node* tmp = nullptr;
    while (ite != nullptr) {
      tmp = ite->next;
      delete ite;
      ite = tmp;
    }
  }
```

从头节点开始遍历，依次删除节点，直到遍历到最后一个节点，因为最后一个节点的`next`指针指向了`nullptr`，所以到此停止。

## 参考链接

* [百度自动驾驶apollo源码解读13:无锁无界队列UnboundedQueue\_H-KING的博客-CSDN博客](https://liujiayu.blog.csdn.net/article/details/129615374)

* [C++原子变量atomic详解 - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/599202353)

* [【数据结构】队列(顺序队列、循环队列、链队列）-CSDN博客](https://blog.csdn.net/Jacky_Feng/article/details/108595654)

