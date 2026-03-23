# Implementing a Stack Using a Linked List in C++

## How push() Works

The push() function adds a new node to the top of the stack.

### Steps

- Create a new node  
- Store the value in the node  
- Set the node’s next pointer to the current top  
- Update top to the new node  

### Example

Before push(40):

Top → 30 → 20 → 10  

After push(40):

Top → 40 → 30 → 20 → 10  

This works because the newest value is always placed at the front.

---

## How pop() Works

The pop() function removes the top node from the stack.

### Steps

- Check if the stack is empty  
- Store the current top node in a temporary pointer  
- Move top to the next node  
- Delete the old top node from memory  

### Example

Before pop():

Top → 40 → 30 → 20 → 10  

After pop():

Top → 30 → 20 → 10  

If the stack is empty, the program prints:

Stack Underflow  

This prevents the program from trying to remove a node that does not exist.

---

## How peek() Works

The peek() function returns the value at the top of the stack without removing it.

### Example

Top → 40 → 30 → 20  

peek() returns 40  

If the stack is empty, the function prints a message and returns -1.

---

## How isEmpty() Works

This function checks whether the stack is empty.

- If top == nullptr, it returns true  
- Otherwise, it returns false  

This is useful before calling pop() or peek().

---

## How display() Works

The display() function prints the stack from top to bottom.

It starts at the top node and moves through the linked list one node at a time until it reaches nullptr.

### Example Output

Stack elements:  
40  
30  
20  
10  

---

## Driver Program

The main() function tests the stack by:

- pushing values into the stack  
- displaying the stack  
- removing the top value  
- checking the top value using peek()  
- testing stack underflow  

---

## Sample Output

Stack elements:  
40  
30  
20  
10  

Top element: 30  

Stack elements:  
30  
20  
10  

Testing underflow:  
Stack Underflow  

---

## Reflection Questions

### 1. Why is a linked list efficient for stack implementation?

A linked list is efficient for a stack because adding and removing elements from the top can be done quickly. There is no need to shift elements like in an array. Also, the stack can grow dynamically without needing a fixed size.

### 2. What is the time complexity of push() and pop() operations?

Both push() and pop() have a time complexity of O(1) because they only update a few pointers and do not require traversing the list.

### 3. What happens if memory is not deallocated after pop()?

If memory is not deallocated after pop(), the removed node stays in memory even though it is no longer being used. This causes a memory leak, which wastes memory and can create problems in larger programs.

### 4. Compare a stack implemented with an array versus a linked list.

A stack implemented with an array is simple and easy to manage, but it usually has a fixed size unless resizing is added.

A stack implemented with a linked list is more flexible because it can grow dynamically as needed. However, it uses extra memory because each node stores a pointer in addition to the data.
