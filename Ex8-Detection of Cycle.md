Nandhitha10
DS_JAVA_MODULE-07
Repository navigation
Code
Pull requests
Agents
Actions
Projects
Security and quality
Insights
You’re making changes in a project you don’t have write access to. Submitting a change will write it to a new branch in your fork Harieenesh/DS_JAVA_MODULE-07, so you can send a pull request.
DS_JAVA_MODULE-07
/
Ex8-Detection of Cycle.md
in
main

Edit

Preview
Indent mode

Spaces
Indent size

4
Line wrap mode

Soft wrap
Editing Ex8-Detection of Cycle.md file contents
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
# Ex8 Detection of Cycle and Finding the Starting Node in a Linked List
## DATE:7/12/2026
## AIM:
To write a program that detects a cycle in a linked list and returns the node where the cycle begins.
If there is no cycle, the program should return null without modifying the linked list.
## Algorithm
1.Start slow = head and fast = head.

2.Move slow by 1 step and fast by 2 steps until they meet or fast becomes null.

3.If fast becomes null, return null (no cycle).

4.Move slow to head, keep fast at meeting point.

5.Move both one step at a time until they meet — this node is the cycle start.


## Program:
```

class DetectCycle {

    static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
            this.next = null;
        }
    }

    static Node detectCycle(Node head) {
        if (head == null || head.next == null) 
            return null;

        Node slow = head;
        Node fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;          
            fast = fast.next.next;     

            if (slow == fast) {        
                break;
            }
        }

        if (fast == null || fast.next == null)
            return null;

Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
No file chosen
Attach files by dragging & dropping, selecting or pasting them.
