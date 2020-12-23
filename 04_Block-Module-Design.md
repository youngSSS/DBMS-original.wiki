# Lock Object Layout

![1](https://user-images.githubusercontent.com/48302757/102960865-3ed2ac80-4526-11eb-96de-ac5c7ed0fe27.png)

# Lock Object Implementation

```cpp
struct lock_t {
	hash_table_entry * sentinel;
	lock_t * prev;
	lock_t * next;
	pthread_cond_t cond;
};
```

# Hash Table Entry Design

![2](https://user-images.githubusercontent.com/48302757/102960870-41cd9d00-4526-11eb-8ca5-d347d6988101.png)

# Hash Table Entry Implementation

```cpp
struct hash_table_entry {
	int table_id;
	int64_t key;
	lock_t * head;
	lock_t * tail;
};
```

# Hash Table Design

**unordered_map** is used for hash table.

Access to hash table entry by table_id and key.

![3](https://user-images.githubusercontent.com/48302757/102960873-42feca00-4526-11eb-9878-fbe119d76620.png)

# Hash Table Implementation

```cpp
unordered_map< int, unordered_map<int64_t, hash_table_entry> > lock_hash_table;
```

# `init_lock_table()`

Initialize global mutex.

Global mutex is used to handle simultaneous requests to lock table sequentially. 

So from now, it is called latch.

```cpp
// lock_table_latch is global mutex
int init_lock_table() {
	pthread_mutex_init(&lock_table_latch, NULL);
	return 0;
}
```

# `lock_acquire(table_id, key)`

### Case 1 : No Predecessor

Initialize hash table entry and new lock object.

Add new lock object to lock list.

In this case, condition variable is not initialized. Because, new lock object does not wait to acquire the entry.

![4](https://user-images.githubusercontent.com/48302757/102960874-442ff700-4526-11eb-80ab-8234caefebd4.png)

### Case 2 : Predecessor is exist

Initialize new lock object.

In this case, condition variable must be initialized to wait until its turn.

Update hash table.

Add new lock object to lock list.

Make new lock object sleep until the predecessor to release its lock by `pthread_cond_wait(&lock_obj->cond, &lock_table_latch)`.

![5](https://user-images.githubusercontent.com/48302757/102960876-44c88d80-4526-11eb-9275-6d5a47c0eebe.png)

# `lock_release(lock_obj)`

### Case 1 : No Successor

Delete lock_obj from lock list and update links.

Free lock_obj.

![6](https://user-images.githubusercontent.com/48302757/102960879-45612400-4526-11eb-96bb-4f1197b2749b.png)

### Case 2 : Successor's lock waiting is exist

Delete lock_obj from lock list and update links.

Send wake up signal to successor.

Free lock_obj.

![7](https://user-images.githubusercontent.com/48302757/102960880-45612400-4526-11eb-9c79-f7b7bf06682a.png)