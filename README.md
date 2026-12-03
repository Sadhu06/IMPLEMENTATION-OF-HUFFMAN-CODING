## IMPLEMENTATION-OF-HUFFMAN-CODING

## NAME : SADHANA S
## REG.NO : 212224230234

## Aim
To implement Huffman coding to compress the data using Python.

## Software Required
Anaconda - Python 3.7

## Algorithm:
## Step1:
Input: Get the input string and calculate the frequency of each character.

## Step2:
Create Nodes: Create tree nodes for each character along with its frequency.

## Step3:
Build Huffman Tree: Sort the nodes by frequency, select the two nodes with the smallest frequencies, and combine them into a new node. Repeat until only one node remains.

## Step4:
Generate Huffman Codes: Traverse the Huffman tree recursively, assigning 0 to the left branch and 1 to the right branch.

## Step5:
Display Output: Print each character along with its corresponding Huffman code.

## Program:
```
# Step 1: Get the input string
input_string = "Sadhana S"

# Step 2: Calculate frequency of each character in the input string
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1# Step 2: Calculate frequency of each character in the input string
    else:
        frequency[char] = 1

# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]

# Step 4: Main function to implement Huffman coding
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]

# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

# Step 6: Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")

```



## Output:

<img width="303" height="184" alt="image" src="https://github.com/user-attachments/assets/dee3c95e-2ebe-475a-a628-3c9793508d21" />



## Result
Thus the huffman coding was implemented to compress the data using python programming.
