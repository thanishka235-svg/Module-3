# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="527" height="285" alt="Screenshot 2026-12-19 205009" src="https://github.com/user-attachments/assets/7f837d10-186d-4562-8bef-4b776d0d9529" />


## Output
['goal', 'sit']

## Result
The words from the list ['goal', 'new', 'user', 'sit', 'eat', 'dinner'] that do not contain the letter 'e' are ['goal', 'sit'].
