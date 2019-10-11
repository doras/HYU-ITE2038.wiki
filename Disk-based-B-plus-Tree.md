
This wiki is for project2 of ITE2038 lecture.

---
# 1. Possible call path of the insert/delete operation


## `Insert`


__insert()__ 함수 호출

1. __find()__ 함수를 호출하여 insert 하려는 key가 tree에 존재하는지 확인
      - 존재한다면, tree의 root를 return하고 __종료__.  

1.  **make_record()** 함수를 호출하여 insert 하려는 value를 가지는 record 생성.

1. insert 함수의 인자로 받은 tree의 root가 NULL이라면,
    - 아직 tree가 존재하지 않는 것 이므로 **start_new_tree()** 함수를 호출하여 주어진 key와 record pointer를 가지는 새로운 tree를 생성하고 root node의 포인터를 return 하고 __종료__.
1. **find_leaf()** 함수를 호출하여 주어진 key가 들어가야 할 leaf node를 찾는다.
2. 해당 leaf node에 새로운 record가 들어갈 자리가 있는지 확인
    - 자리가 있다면, **insert_into_leaf()** 함수를 호출하여 적절한 위치에 key와 record를 삽입 후 root node를 return하고 __종료__.
3. 자리가 없다면, **insert_into_leaf_after_splitting()** 함수를 호출
    1. **make_leaf()** 함수로 새로운 leaf node를 생성.

    2. **cut()** 함수를 이용해 적절하게 반으로 나누어서 해당 leaf와 new leaf에 key와 pointer들을 담음.

    3. leaf와 new leaf, new leaf의 가장 작은 key를 인자로 하여 **insert_into_parent()** 함수 호출
        1. leaf의 parent가 NULL이라면,
            - **insert_into_new_root()** 함수를 호출하여 새로운 root를 만들고 인자로 받은 두 node를 연결하여 root를 return 후 __종료__.
        21. parent에 새로운 key와 child를 추가할 공간이 있는지 확인.
            - 있다면, **insert_into_node()** 함수를 호출하여 추가한 후 root를 return 후 __종료__.
        3. 자리가 없다면, **insert_into_node_after_splitting()** 함수를 호출
            - **6.** 에서의 *insert_into_leaf_after_splitting()* 함수와 비슷한 동작을 recursion하게 반복.

## `Delete`


__delete()__ 함수 호출

1. __find()__ 함수와 **find_leaf()** 함수를 호출하여 delete 하려는 record와 해당 record가 존재하는 leaf를 찾음.

1. 찾은 record 혹은 leaf node가 NULL인지 확인.
    - 만약 둘 중 하나라도 NULL이라면 root를 return 하고 __종료__.

1. 둘 다 NULL이 아니라면, 해당 leaf에서 record를 delete하기 위해 **delete_entry()** 함수 호출.
    1. **remove_entry_from_node()** 함수를 호출하여 해당 node에서 key와 pointer를 지움.

    1. 만약 해당 node가 root라면, **adjust_root()** 함수 호출 후 결과값을 return.
        - nonempty root라면 바로 return. 
        - empty root이고 leaf node라면 root를 free하고 NULL을 return. 
        - empty root이고 internal node라면 현재 root를 free하고 child node를 new root node로 return.
        
    1. remove 후 해당 node의 key의 개수가 허용 가능한 범위라면 root node를 return.

    1. **get_neighbor_index()** 함수를 호출하여 현재 node 바로 왼편의 sibling node를 고름.
        - 현재 node가 leftmost라면 우측 sibling을 고름.
    
    1. 고른 sibling node와 현재 node의 key 개수를 더했을 때, b+-tree node의 capacity 보다 작다면, **coalesce_nodes()** 함수를 호출.
        1. 현재 node가 leaf node라면 두 node의 모든 key와 pointer, 우측 sibling node의 last pointer를 좌측 sibling에 붙임.
        1. nonleaf node라면, key와 pointer, parent node에서 현재 두 노드 사이의 key인 k_prime을 좌측 sibling에 붙임.
        1. 우측 sibling을 free한 후, **delete_entry()** 를 호출하여 parent node에서 k_prime과 우측 sibling에 대한 pointer를 delete. (순서도 상 **3.1.** 부터 반복)
    
    1. b+-tree node의 capacity 보다 작지 않다면, **redistribute_nodes()** 함수를 호출.
        - sibling node에서 key-pointer pair 하나를 현재 node로 가져옴.
1. delete 한 record를 free 하고 root를 return 후 __종료__.


# 2. Detail flow of the structure modification (split, merge)

## `split`

- 가능한 첫 발생은 Case_1 이다.

### Case_1: In leaf node
1. key값을 비교하여 new record를 insert하기에 적절한 곳을 찾는다.
1. key와 pointer에 대한 임시 배열을 만들어서 해당 node의 key와 pointer들을 복사한 뒤, 임시 배열에 new key와 new record를 insert한다.
1. key와 pointer의 앞 절반을 기존의 leaf에 다시 복사한다.
1. key와 pointer의 나머지 절반은 새로 만든 leaf node에 복사한다.
1. 새로 만든 leaf node의 마지막 pointer를 기존의 leaf에 있던 것으로 하고, 기존 leaf의 마지막 pointer는 새로 만든 leaf node의 주소로 한다.
1. 두 leaf node의 pointer 배열의 나머지 비어있는 칸은 NULL로 초기화한다.
1. 새로 만든 leaf node의 parent node를 기존 leaf node의 parent와 같게 한다.
1. 새 leaf node의 첫번째 key값을 두 node 사이의 key 값으로 하여 parent node에 새 leaf node와 이 key 값을 insert한다.
<br/><br/>

- parent가 NULL인 경우, Case_3 발생.
- parent에 insert할 공간이 없을 경우, Case_2 발생.

### Case_2: In internal node (except root node)
1. key와 pointer에 대한 임시 배열을 만들어서 해당 node의 key와 pointer들을 복사한 뒤, 지정된 위치에 new key와 new pointer을 insert한다.
1. key와 pointer의 앞 절반을 기존의 node에 다시 복사한다.
1. key 중 가운데 값을 k_prime 값으로 저장해 놓는다.
1. key와 pointer의 k_prime 뒤 나머지 절반은 새로 만든 node에 복사한다.
1. 새로 만든 node의 parent node를 기존 node의 parent와 같게 한다.
1. 새 node의 모든 child node들의 parent를 새 node로 설정한다.
1. 두 node의 parent node에 새 node와 k_prime 값을 insert한다.
<br/><br/>

- parent가 NULL인 경우, Case_3 발생.
- parent에 insert할 공간이 없을 경우, 다시 Case_2 발생.

### Case_3: In root node
1. 새로운 node를 하나 만든다.
1. 새 node에 주어진 key를 하나 넣고, 주어진 두 child node를 각각 넣는다.
1. 두 child의 parent를 새 node로 바꾼 후, 새 node의 parent를 NULL로 하고 return한다.

<br/><br/>

## `merge`

- 가능한 첫 발생은 Case_1 이다.

### Case_1: In leaf node
1. merge할 대상 neighbor node를 구한다.
    - 현재 leaf의 바로 왼쪽 sibling node로 하되,
    - 현재 leaf가 leftmost child라면 바로 오른쪽 sibling node로 잡는다.
1. 두 leaf 중 왼쪽 leaf의 key, pointer 배열 뒤에 이어서 오른쪽 leaf의 key pointer들을 복사한다.
1. 오른쪽 leaf의 마지막 pointer를 왼쪽 leaf의 마지막 pointer로 옮겨온다.
1. parent node에서 오른쪽 leaf node와 두 node 사이의 key값을 delete한다.
1. 오른쪽 leaf node를 free한다.
<br/><br/>

- parent가 root이고, delete 후 empty node가 되었다면 Case_3 발생.
- parent가 delete 후 허용 가능한 최소 key 보다 적은 key를 가진 경우, Case_2 발생.

### Case_2: In internal node (except root node)
1. merge할 대상 neighbor node를 구한다.
    - 현재 node의 바로 왼쪽 sibling node로 하되,
    - 현재 node가 leftmost child라면 바로 오른쪽 sibling node로 잡는다.
1. 두 node의 parent node에서 두 node 사이의 key 값을 k_prime 으로 저장해 놓는다.
1. 두 node 중 왼쪽 node의 key 배열 뒤에 k_prime값을 추가한다.
1. 왼쪽 node의 key, pointer 배열 뒤에 오른쪽 node의 key, pointer 값들을 복사해온다.
1. 옮겨온 child node들의 parent 값을 왼쪽 node로 바꿔준다.
1. parent node에서 오른쪽 node와 k_prime 값을 delete한다.
1. 오른쪽 node를 free한다.
<br/><br/>

- parent가 root이고, delete 후 empty node가 되었다면 Case_3 발생.
- parent가 delete 후 허용 가능한 최소 key 보다 적은 key를 가진 경우, 다시 Case_2 발생.

### Case_3: In root node
1. empty root node이고 leaf node이라면
    - root node를 free하고 새로운 root를 NULL로 설정.
1. empty root node이고 non-leaf node라면
    - 유일한 child node를 새로운 root node로 하고 현재 root node는 free.

# 3. (Naïve) designs or required changes for building on-disk b+ tree

- File manager API
    - `in-memory page structure` : Header, Internal, Leaf, Free page 모두를 표현할 수 있도록 generic하게 구현. 4096 Byte.
    - `pagenum_t file_alloc_page()` : Allocate an on-disk page from the free page list.
    - `void file_free_page(pagenum_t pagenum)` : Free an on-disk page to the free page list.
    - `void file_read_page(pagenum_t pagenum, page_t* dest)` : Read an on-disk page into the in-memory page structure(dest).
    - `void file_write_page(pagenum_t pagenum, const page_t* src)` : Write an in-memory page(src) to the on-disk page.  
- 4 kinds of pages
    - `Header Page` : Free page number[0-7], Root page number[8-15], Number of pages[16-23]
    - `Free Page` : Next free page Number[0-7]
    - `Leaf Page` : Page Header[0-15], Right Sibling Page Number[120-127],  31 records
    - `Internal Page` : Page Header[0-15], One more page number[120-127], 248 key-page_number pairs
    - Page Header : Parent page Number[0-7], Is Leaf[8-11], Number of keys[12-15]
- Implementation of 4 commands
    - `int open_table (char *pathname)`
        - If exist, open the data file. If not exist, create a data file.
        - If success, return the unique table id. Otherwise, return negative value.
        - close command가 실행되기 전 까지의 모든 db command는 이 때 열어놓은 table 내에서 동작.
    - `int db_insert (int64_t key, char * value)`
        - Insert input record to data file at the right place.
        - If success, return 0. Otherwise, return non-zero value.
        - b+-tree structure을 이용해 적절한 위치 탐색 후 삽입.
    - `int db_find (int64_t key, char * ret_val)`
        - Find the record containing input ‘key’.
        - If found matching ‘key’, store matched ‘value’ string in ret_val and return 0. Otherwise, return non-zero value.
        - key가 일치하는 record를 찾아, record의 `char value[120]`의 string 내용을 ret_val에 복사하여 return.
    - `int db_delete (int64_t key)`
        - Find the matching record and delete it if found.
        - If success, return 0. Otherwise, return non-zero value.
        - b+-tree structure을 이용해 적절한 위치 탐색 후 삭제.
    - `int close_table (void)`
        - Close the opened data file.
        - If success, return 0. Otherwise, return non-zero value.
        - open command로 열어놓은 data file을 닫는 command.

- To reduce heavy disk I/O, resulting in performance degradation
    - [ ] `Delayed Merge` : Do not merge a page until all keys in the page have deleted.

- Useful System Call Function
    - `int open(const char *pathname, int flags);`
    - `int close(int fd);`
    - `ssize_t pread(int fd, void *buf, size_t count, off_t offset);`
    - `ssize_t pwrite(int fd, const void *buf, size_t count, off_t offset);`


# 4. Real implementation of Disk-based B+ Tree

- [x] Page number
    - Implemented as offset of that page from the beginning of file.
    - Header page has page number, 0. This looks invalid page number.   
      But, since header page is never pointed by any other page, it doesn't matter.
- [x] In-memory page structure
    - Implemented as union of 4 kinds of pages (4096 Byte).
    - Additional field
        - enumeration type value for marking what kind of pages it is.
- [ ] Save the information of header page.
- [x] Read or Write header page only in db_command function