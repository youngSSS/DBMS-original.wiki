# Lock Layout

### 1. Lock Object Layout

![1](https://user-images.githubusercontent.com/48302757/102961009-a38e0700-4526-11eb-9cfd-1833a5f24211.png)

### 2. Lock Table Entry Layout

![2](https://user-images.githubusercontent.com/48302757/102961017-a7218e00-4526-11eb-92a1-ff8d096bfe4b.png)

# Lock Implementation

### 1. Lock Object

```cpp
struct lock_t {
	int trx_id;
	int lock_mode;
	int is_waiting;
	int undo;
	lock_table_entry * sentinel;
	lock_t * prev;
	lock_t * next;
	lock_t * trx_prev;
	lock_t * trx_next;
	pthread_cond_t cond;
};
```

### 2. Lock Table Entry

```cpp
struct lock_table_entry {
	int table_id;
	int64_t key;
	lock_t * head;
	lock_t * tail;
};
```

# Lock Manager

![3](https://user-images.githubusercontent.com/48302757/102961018-a7218e00-4526-11eb-8a9f-d35849fc21e7.png)

# Lock Mode

**0 is shared lock**

shared lock means that lock can be accessed by other S lock objects.

**1 is exclusive lock**

exclusive lock mean that lock can not be accessed by any other lock objects.

# Lock Aquire

`lock_acquire(table_id, key, trx_id, lock_mode)`

lock_acquire(2, 5, 7, 1) means that transaction 7 is trying to get a lock of table 2's key 5 with exclusive lock mode.

### Case 1 : No Predecessor

Initialize hash table entry and new lock object.

Add new lock object to lock list.

In this case, condition variable is not initialized. Because, new lock object does not wait to acquire the entry.

![4](https://user-images.githubusercontent.com/48302757/102961022-a7ba2480-4526-11eb-8f6c-46770d0cc696.png)

### Case 2 : Predecessor is exist

In this case, we only care about whether new lock object's Trx exists in working lock list.

new lock object's Trx can not be in waiting lock list. It's impossible to occur !!!

So, new lock object's Trx exists in lock list means that it exists in working lock list.

![5](https://user-images.githubusercontent.com/48302757/102961024-a852bb00-4526-11eb-99fa-5b5736a0192a.png)

**Case 2 - 1 : new lock object's Trx exists in lock list**

1. Working lock is X lock

    ![6](https://user-images.githubusercontent.com/48302757/102961026-a8eb5180-4526-11eb-8b7b-b9bb11ff51be.png)

    Trx can acquire lock thank to Lock 1.

    new lock object's lock mode doesn't matter, because Lock 1 is X mode.

2. Working lock is S lock
    1. new lock object is S lock

        ![7](https://user-images.githubusercontent.com/48302757/102961027-a8eb5180-4526-11eb-8677-09d34a8f63f4.png)

        Whatever waiting lock exist or not, new lock object can acquire lock.

    2. new lock object is X lock
        1. Direct

            ![8](https://user-images.githubusercontent.com/48302757/102961029-a983e800-4526-11eb-9fe9-ea11fb6a7d8e.png)

            ![9](https://user-images.githubusercontent.com/48302757/102961030-aa1c7e80-4526-11eb-9627-d2ca9990bec0.png)

            Trx can acquire lock by upgrading S working lock to X working lock.

        2. Wait

            If **Deadlock** is detected, abort.

            Else, new lock object must wait until Trx2 releases its lock.

            ![10](https://user-images.githubusercontent.com/48302757/102961031-aa1c7e80-4526-11eb-99d3-175025438cac.png)

**Case 2 - 2 : trx_id lock does not exist in lock list**

1. Tail lock is working lock
    1. Tail lock is S lock
        1. new lock object is S lock

            No **Deadlock** in this case.

            ![11](https://user-images.githubusercontent.com/48302757/102961038-ab4dab80-4526-11eb-848b-bb0086b234ba.png)

        2. new lock object is X lock

            If **Deadlock** is detected, abort.

            Else, add new lock object to lock list and make it sleep.

            ![12](https://user-images.githubusercontent.com/48302757/102961039-abe64200-4526-11eb-9a28-f9c20e6aba9b.png)

    2. Tail lock is X lock

        If **Deadlock** is detected, abort.

        Else, add new lock object to lock list and make it sleep.

        ![13](https://user-images.githubusercontent.com/48302757/102961041-abe64200-4526-11eb-8229-ccd4b4870395.png)

2. Tail lock is waiting lock

    If **Deadlock** is detected, abort.

    Else, add new lock object to lock list and make it sleep.

    ![14](https://user-images.githubusercontent.com/48302757/102961042-ac7ed880-4526-11eb-99ac-e4114904f395.png)

# Lock Release

`lock_release(lock_obj)`

### Case 1 : lock_obj is a head of lock list

**Case 1 - 1 : lock_obj is the only lock of lock list**

Delete lock_obj from lock list and update links.

Free lock_obj.

![15](https://user-images.githubusercontent.com/48302757/102961047-ac7ed880-4526-11eb-99f2-b5dc83222119.png)

**Case 1 - 2 : lock_obj is not the only lock of lock list**

1. lock_obj's next lock is working lock

    ![16](https://user-images.githubusercontent.com/48302757/102961049-ad176f00-4526-11eb-91f9-b3ce2a65cf2e.png)

    Change head and free lock_obj.

2. lock_obj's next lock is waiting lock, send signal
    1. lock_obj's next lock is S waiting lock

        ![17](https://user-images.githubusercontent.com/48302757/102961051-adb00580-4526-11eb-8565-fc939a72ed0d.png)

        Send signal to every possible locks.

        Free lock_obj.

    2. lock_obj's next lock is X waiting lock

        ![18](https://user-images.githubusercontent.com/48302757/102961052-adb00580-4526-11eb-8e8e-2d7d6a7c4099.png)

        Send signal to only Lock 2, because Lock 2 is X mode.

        Free lock_obj.

### Case 2 : lock_obj is not a head of lock list

**Case 2 - 1 : release by abort**

when `release(lock_obj)` is called by abort situation, be careful about below case.

By releasing Lock 3, Lock 4 & Lock 5 can work. So send a signal to them.

![19](https://user-images.githubusercontent.com/48302757/102961053-ae489c00-4526-11eb-900a-86c1f3a976ea.png)

Without upper case, 'lock_obj is not a head of lock list' means that there is still working lock except lock_obj, so lock_obj can not send a signal.

Just update lock list.

### *Important*

**Condition 1** - One working lock is left

**Condition 2** - First waiting lock's trx is same with one left working lock's trx

![20](https://user-images.githubusercontent.com/48302757/102961054-aee13280-4526-11eb-8627-0a6e5e0047f2.png)

After release lock_obj, if lock list satisfies Condition 1 & 2, it is **fig 2**.

**fig 2** means that although Trx1 has S lock, Trx1 was waiting to acquire X lock.

So, change the Trx1's lock mode to X like **fig 3** to acquire a lock.

# Transaction Layout

### 1. Transaction Layout

![21](https://user-images.githubusercontent.com/48302757/102961055-aee13280-4526-11eb-898b-ad4b19d2679d.png)

### 2. Undo Log Layout

![22](https://user-images.githubusercontent.com/48302757/102961056-af79c900-4526-11eb-8b23-28cf73419e97.png)

# Transaction Implementation

### 1. Transaction Layout

```cpp
struct trx_t {
	int trx_id;
	lock_t * next;
	lock_t * tail;
	unordered_map< int, unordered_map< int, undoLog > > undo_log_map;
};
```

### 2. Undo Log Layout

```cpp
struct undoLog {
	int table_id;
	int64_t key;
	char old_value[120];
};
```

# Transaction Manager

![23](https://user-images.githubusercontent.com/48302757/102961057-af79c900-4526-11eb-8e29-233beb8d7a14.png)

# Deadlock Detection

Deadlock detection occurs at `lock_acquire(table_id, key, trx_id, lock_mode)`.

Deadlock can be detected only below 4 cases.

### Case 1

Although transaction has S lock, it waits to acquire X lock.

![24](https://user-images.githubusercontent.com/48302757/102961058-b0125f80-4526-11eb-8e2b-a9613bab27dd.png)

### Case 2

Tail is S mode working lock & new lock object is X mode.

![25](https://user-images.githubusercontent.com/48302757/102961062-b0aaf600-4526-11eb-85d2-36625cec2c68.png)

### Case 3

Tail is X mode working lock & new lock object is S/X mode.

![26](https://user-images.githubusercontent.com/48302757/102961063-b1438c80-4526-11eb-9a88-0fdb63457100.png)

### Case 4

Tail is S/X mode waiting lock & new lock object is S/X mode.

![27](https://user-images.githubusercontent.com/48302757/102961065-b1438c80-4526-11eb-8e6e-0ebfdfef2394.png)

To detect deadlock, lock manager calls `get_wait_for_list(lock_obj, is_visit)` at transaction manager.

`get_wait_for_list(lock_obj, is_visit)` returns the list of trx_id which new lock object is waiting for.

If the returned list has new lock object's trx_id, it means a cycle in dependency graph.

Else, there is no deadlock

# Abort & Rollback

In transaction manager, `trx_abort(trx_id)` conducts abort operation.

Release locks of transaction list.

If lock had been updated record, rollback the value of record by using **undo log**.

# Undo Log

When do the update, log the old value by `trx_logging(lock_obj, old_value)` function.

2 cases

### Case 1 : Log is not exist

If the record's log is not exist, log it.

Log is not exist means that record's value is the one which should be rollback when abort happens.

### Case 2 : Log already exist

Do not log.

Because, log already has the value which should be rollback when abort happens.