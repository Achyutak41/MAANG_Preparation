🚀 MAANG Fresher Prep: Java DSA & Backend Roadmap

A structured repository documenting my preparation for Software Development Engineer (SDE-1 / New Grad) roles in Java and Backend Engineering, starting with a 3-Day Core Pattern Warmup before transitioning into a 5-Month (14 hrs/week) Roadmap.

🛠️ Tech Stack & Setup

• Language: Java 17+ (java.util.* Collections: HashMap, HashSet, ArrayDeque, PriorityQueue)
• Platforms: LeetCode & HackerRank
• Focus Areas: Data Structures & Algorithms, Low-Level Design (OOP/SOLID), Spring Boot Backend Development, and Core CS Fundamentals (OS, DBMS, Computer Networks).

🧠 Core Algorithmic Concepts (Pre-Warmup Foundation)

Before jumping into complex problems, this repository focuses on mastering three foundational mental models:

1. Hashing & Prefix Sums

• Core Idea: Trade O(N) memory (HashMap / HashSet) to eliminate nested O(N²) loops via O(1) lookups. Use running prefix sums (prefix[R] - prefix[L - 1]) for instant subarray sum queries.
• Key Java Idiom: map.put(key, map.getOrDefault(key, 0) + 1);
• HackerRank Practice: Left Rotation, Sparse Arrays, Two Strings, Sherlock and Anagrams

2. Two Pointers & Sliding Window

• Core Idea: Shrink O(N²) subarray/pair searches down to O(N) using two indices (left and right). Expand right to explore new elements and advance left whenever a window constraint is violated.
• Key Java Idiom: Two-pointer traversal with String.charAt() or sorted arrays (Arrays.sort()).
• HackerRank Practice: Java Substring Comparisons, Java Anagrams, Pairs

3. Stacks & Monotonic Stacks

• Core Idea: Use LIFO stacks for nested structures, and maintain elements (or indices) in strictly increasing/decreasing order to find the Next Greater or Previous Smaller element in a single O(N) pass.
• Key Java Idiom: Deque<Integer> stack = new ArrayDeque<>(); (preferred over legacy Stack)
• HackerRank Practice: Java Stack, Balanced Brackets, Maximum Element, Largest Rectangle

📅 3-Day Java Warmup Schedule (1 Easy + 1 Medium + 1 Hard / Day)


Day	Focus Pattern	Easy	Medium	Hard	Status
Day 1 (Fri)
	Hashing & Prefix Sums	1. Two Sum	560. Subarray Sum Equals K	41. First Missing Positive	⬜
Day 2 (Sat)
	Two Pointers & Sliding Window	125. Valid Palindrome	3. Longest Substring Without Repeating Characters	76. Minimum Window Substring	⬜
Day 3 (Sun)
	Stacks & Monotonic Stack	20. Valid Parentheses	739. Daily Temperatures	84. Largest Rectangle in Histogram	⬜


📂 Repository Structure

Show Code
Download diagram SVG

📝 Problem-Solving Workflow (UMPIRE)

1. Understand: Clarify constraints (\(N \le 10^5 \implies O(N \log N)\) or O(N)) and edge cases.
2. Match & Plan: Identify the pattern and state time/space complexity before coding.
3. Implement: Write clean, modular Java without relying on IDE autocomplete.
4. Review: Dry-run edge cases (empty inputs, duplicates, long overflow) out loud.