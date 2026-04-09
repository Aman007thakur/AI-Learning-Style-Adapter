# Outputs

## Binary Search
### Beginner Output
Binary Search — Super Simple Explanation
📦 Real-life analogy
5

Imagine you are finding a word in a dictionary 📖:

You don’t start from page 1
You open somewhere in the middle
If your word comes before, you go left
If it comes after, you go right
Repeat until you find it

👉 This is exactly how binary search works!

🧠 Simple Explanation

Binary Search is a way to find something fast in a sorted list.

Steps:

Look at the middle element
If it is the target → ✅ done
If target is smaller → search left side
If target is bigger → search right side
Repeat until found
📊 Example

List:
[2, 4, 6, 8, 10, 12, 14]
Find: 10

Middle = 8
10 > 8 → go right
New middle = 12
10 < 12 → go left
Found 10 ✅
⚡ Key Idea

👉 Instead of checking every element,
Binary Search cuts the list in half each time

🚀 Why it's powerful
Very fast 🔥
Works best on sorted data
Used in searching, coding interviews, apps, databases

### Intermediate Output

Binary Search — Structured Explanation
1️⃣ Step-by-Step Algorithm

👉 Condition: The array must be sorted

Steps:

Set two pointers:
low = 0
high = n - 1
Repeat until low <= high:
Find middle index:
mid = (low + high) / 2
Compare:
If arr[mid] == target → ✅ return index
If target < arr[mid] → move left
→ high = mid - 1
If target > arr[mid] → move right
→ low = mid + 1
If not found → return -1
2️⃣ Dry Run Example
Given:

Array → [2, 4, 6, 8, 10, 12, 14]
Target → 10

Step 1:
low = 0, high = 6
mid = (0+6)/2 = 3
arr[mid] = 8

👉 10 > 8 → search right
➡️ low = 4

Step 2:
low = 4, high = 6
mid = (4+6)/2 = 5
arr[mid] = 12

👉 10 < 12 → search left
➡️ high = 4

Step 3:
low = 4, high = 4
mid = 4
arr[mid] = 10

✅ Found at index 4

3️⃣ Time Complexity
Best Case:
O(1) → found at middle immediately
Worst Case:
O(log n) → keeps dividing array

👉 Why?
Each step cuts the search space in half

4️⃣ Space Complexity
Iterative version:
O(1) (no extra space)
Recursive version:
O(log n) (due to function calls)
🔥 Key Takeaways
Works only on sorted data
Much faster than linear search
Uses divide and conquer
Core topic for coding interviews


### Interview-Level Output 

Binary Search — Interview Ready Guide
💻 Optimized C++ Code

    #include <bits/stdc++.h>
    using namespace std;

    int binarySearch(vector<int>& arr, int target) {
    int low = 0, high = arr.size() - 1;

    while (low <= high) {
        // Optimized mid to avoid overflow
        int mid = low + (high - low) / 2;

        if (arr[mid] == target)
            return mid;
        else if (arr[mid] < target)
            low = mid + 1;
        else
            high = mid - 1;
    }

    return -1; // not found
    }

⚠️ Edge Cases
🔹 Empty array
→ return -1
🔹 Single element
If matches → return index
Else → -1
🔹 Target not present
→ loop ends, return -1
🔹 Duplicates in array
→ may return any one occurrence
🔹 Very large array
→ use mid = low + (high - low)/2 (avoid overflow)
❌ Common Mistakes
🔸 Using mid = (low + high) / 2
→ may cause integer overflow
🔸 Forgetting low <= high
→ leads to infinite loop
🔸 Updating wrong pointer
Should be:
low = mid + 1
high = mid - 1
🔸 Applying on unsorted array
→ ❌ wrong results
🔸 Missing edge cases (empty / single element)
🎯 3 Important Interview Questions
1️⃣ First & Last Occurrence (Duplicates)

👉 Find first or last position of target
💡 Modify binary search conditions

2️⃣ Search in Rotated Sorted Array

👉 Example: [4,5,6,7,0,1,2]
💡 One half is always sorted → use that

3️⃣ Find Square Root (Binary Search on Answer)

👉 Find √n without using sqrt()
💡 Search space = [1 → n]

🚀 Pro Tip (Very Important)

👉 Binary Search is not just for arrays

You can apply it on:

Answers (minimum / maximum problems)
Monotonic functions
Search space problems
