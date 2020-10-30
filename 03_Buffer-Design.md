# Buffer Layout

### 1. Buffer Header

![image](https://user-images.githubusercontent.com/48302757/97677044-fc1bc780-1ad4-11eb-816e-997265ef33f1.png)

### 2. Buffer

![image](https://user-images.githubusercontent.com/48302757/97677041-f9b96d80-1ad4-11eb-8ac3-b8ae868b70fa.png)

# Buffer Implementation

### 1. Buffer Header

```cpp
typedef struct BufferHeader {
	map<pagenum_t, framenum_t> hash_table[NUM_TABLES];
	framenum_t free_framenum;
	int buffer_size;
	framenum_t LRU_head;
	framenum_t LRU_tail;
} BufferHeader;
```

### 2. Buffer

```cpp
typedef struct buffer_t {
	page_t frame;
	int table_id;
	pagenum_t pagenum;
	int8_t is_dirty;
	uint32_t pin_cnt;
	framenum_t next_of_LRU;
	framenum_t prev_of_LRU;
} buffer_t;
```

# Hash Table

10 hash tables for each table (== each data file).

'map' container is used for hash table.

### Get frame number by table id & page number

frame number is obtained by hash_table[table_id][pagenum]

![image](https://user-images.githubusercontent.com/48302757/97677050-fde58b00-1ad4-11eb-8d91-f13fa0584f73.png)

# Buffer Manager

buffer_manager.c is a **Buffer Manager**.

![image](https://user-images.githubusercontent.com/48302757/97677056-ffaf4e80-1ad4-11eb-8c39-aa15c2486feb.png)

### Main Functions

### `buf_init_db(num_buf)`

Allocate memory and initialize buffer.

### `buf_shutdown_db()`

Flush and close table from 1 to 10.

Free buffer.

Initialize **Pathname** and **Open_cnt**. (**Pathname** and **Open_cnt** is explained in below **Table Id Management** section)

### `LRU_linking(framenum)`

Change LRU head to frame having framenum.

![image](https://user-images.githubusercontent.com/48302757/97677064-01791200-1ad5-11eb-8407-fdde917999c6.png)

### `LRU_policy()`

Description is in below **LRU Policy** section.

### `buf_alloc_frame(table_id, pagenum)`

Description is in below **Buffer Frame Allocation Design** section.

### `get_framenum(table_id, pagenum)`

Returns frame number of page.

**Case 1** : Buffer dose not have a requested page

→ Get frame number by `buf_alloc_frame(table_id, pagenum)`.

**Case 2** : Buffer has a requested page

→ Get frame number from hash_table.

→ hash_table[table_id][pagenum] has frame number. (Detail is in above **Hash Table** section)

### `buf_read_page(table_id, pagenum, dest)`

Get frame number by `get_framenum(table_id, pagenum)` and copy frame to dest.

Calls `LRU_linking(framenum)` to maintain LRU sequence.

### `buf_write_page(table_id, pagenum, src)`

Get frame number by `get_framenum(table_id, pagenum)` and copy src to frame.

Calls `LRU_linking(framenum)` to maintain LRU sequence.

# LRU Policy

### Doubly Linked List

**Head** and **Tail** are positioned in buffer header.

**Head** points most recently used frame.

**Tail** points least recently used frame.

![image](https://user-images.githubusercontent.com/48302757/97677068-03db6c00-1ad5-11eb-9aef-efcc977d8673.png)

### Get a victim

- **Case 1** : Tail's pin count is 0

    Take a tail as a victim.

    ![image](https://user-images.githubusercontent.com/48302757/97677073-05a52f80-1ad5-11eb-831a-ac030f296175.png)

- **Case 2** : Tail's pin count is not 0

    If frame's pin count is not 0, it can not be victim.

    - **Case 2 - 1** : frame is exist which pin count is 0

        Take a tail's previous frame as a victim. Because previous frame is LRU except tail.

        ![image](https://user-images.githubusercontent.com/48302757/97677077-08a02000-1ad5-11eb-8c35-c46caa647b8c.png)

        If previous frame's pin count is not 0, it goes recursively in same way, until arrives at frame which has pin count 0.

        ![image](https://user-images.githubusercontent.com/48302757/97677082-0b027a00-1ad5-11eb-90c5-fce730e6a5db.png)

    - **Case 2 -2** : All frame's pin count is not 0

        If all frame's pin count is not 0, traverse until find pin count 0.

        Frame's pin count will be turned into 0 by other user. (Not this project scope)

        ![image](https://user-images.githubusercontent.com/48302757/97677086-0ccc3d80-1ad5-11eb-85f7-754102150856.png)

```cpp
framenum_t LRU_policy() {
	framenum_t framenum;

	framenum = buffer_header.LRU_tail;

	while (true) {
		
		// This frame is not in-use
		if (buffer[framenum].pin_cnt == 0) {
			
			// Write frame to disk for data consistency
			if (buffer[framenum].is_dirty == 1)
				file_write_page(buffer[framenum].table_id, buffer[framenum].pagenum, &buffer[framenum].frame);

			// Delete pagenum-framenum pair from hash table
			buffer_header.hash_table[buffer[framenum].table_id].erase(buffer[framenum].pagenum);	

			break;
		}

		// Advance to next LRU frame
		else
			framenum = buffer[framenum].prev_of_LRU;
	}

	return framenum;
}
```

# Buffer Frame Allocation Design

If buffer does not have a requested page on frame, it should read requested page from disk to buffer. 

In this case, buffer needs frame for requested page from disk.

There is 2 cases below.

If buffer has empty frame, use case 1.

Otherwise, use case 2.

```cpp
/* Case 1 : Buffer has no empty frame */

if (buffer_header.free_framenum == buffer_header.buffer_size)
	framenum = LRU_policy();

/* Case 2 : Buffer has empty frame */

else {
	framenum = buffer_header.free_framenum;
	buffer_header.free_framenum++;
}
```

### Case 1 : Buffer has empty frame

Buffer header manages empty frame by `free_framenum`**.**

Buffer header gives empty frame number sequentially from 0 to (`buffer_size` - 1).

### Case 2 : Buffer has no empty frame

When buffer header's `free_framenum` is equal to `buffer_size`, it means buffer is full.

Once buffer gets full, only **case 2** is occurred.

Because, after buffer gets full, only **replacement** is occurred by LRU policy. 

In this case, use `LRU_policy()` to get a victim.

# Pin & Unpin

### Pin

`buf_read_page(table_id, pagenum, dest)`

`buf_write_page(table_id, pagenum, src)`

When above functions are called by **Index Manager**,  the frame's pin count is increased by 1.

### Unpin

**Buffer Manager**'s unpin function (`un_pin(table_id, pagenum, unpin_cnt)`) is called by **Index Manager**.

**Index Manager** calls it when the page's operation is completed.

Unpin example

```cpp
header_page = make_page();
buf_read_page(table_id, 0, header_page);
un_pin(table_id, 0, 1);
root_pagenum = header_page->h.root_pagenum;
free(header_page);
```

In this case, only read operation is required to header_page.

So, unpin header_page's frame right after `buf_read_page()`.

# Table Id Management

3 arrays are used to manage table id.

```cpp
string Pathname[11] = {"", };
uint8_t Is_open[11] = {0, };
uint8_t Open_cnt = 0;
```

**Pathname[]** has a pathname of data file, and it's index is table_id.

**Is_open[]** has a file descriptor of data file, and it's index is table_id. If Is_open[x] is 0, it means table having table_id x is not opening table.

**Open_cnt** is used to allocate table_id and count the number of data file which is opened from start to now.

table_id is allocated by below code.

```cpp
int get_table_id (string pathname) {

	for (int i = 1; i <= 10; i++) {
		if (pathname == Pathname[i])
			return i;
	}

	if (Open_cnt == 10) return -2;

	return ++Open_cnt;
}
```

- Case 1 : 'pathname' data file has been opened before

    If 'pathname' is in **Pathname[]** array, it means 'pathname' data file was opened before with table_id 'i'. 

    So, returns 'i' as table_id.

- Case 2 : 'pathname' data file has not been opened before
    - Case 2 - 1 : 10 data files are already opened

        return -2 as error code

    - Case 2- 2 : less than 10 data files are opened

        return ++**Open_cnt**

# Hit Ratio & Time (Result)

**Insert (Buffer On / Buffer Off)**

→ Insert 1 to 1,000,000

![image](https://user-images.githubusercontent.com/48302757/97677088-0f2e9780-1ad5-11eb-9bab-5d8e232a412a.png)

**Delete (Buffer On / Buffer Off)**

→ Delete 101 to 999,900

![image](https://user-images.githubusercontent.com/48302757/97677092-10f85b00-1ad5-11eb-96b5-d4b6830aba66.png)

**Find (Buffer On / Buffer Off)**

→ Find 999,001

![image](https://user-images.githubusercontent.com/48302757/97677097-12c21e80-1ad5-11eb-9a64-432847487919.png)

# Buffer Summary

![image](https://user-images.githubusercontent.com/48302757/97677103-15247880-1ad5-11eb-94f4-ce77050ca475.png)

# Layered Architecture

![image](https://user-images.githubusercontent.com/48302757/97677112-181f6900-1ad5-11eb-84c3-591d9fd42cc9.png)