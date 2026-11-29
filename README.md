# Smart-Campus-Navigation-and-Facility-Analytics-System
A C++ program that loads campus data from text files and allows users to search for facilities by ID, name, or category, explore campus building connections, find reachable buildings and shortest paths using BFS, browse and modify a department hierarchy, perform department tree traversals, view department statistics, and generate facility category and graph connectivity reports.

# Link to GitHub Repository
https://github.com/desquivel15/Smart-Campus-Navigation-and-Facility-Analytics-System.git

# Build Instructions

Compile the program using g++:

g++ -std=c++17 -Iinclude src/main.cpp src/CampusGraph.cpp src/DepartmentTree.cpp src/Facility.cpp src/HashTable.cpp src/FacilityManager.cpp src/RuleHelper.cpp -o campus

# Run Instructions

Run the program using the default data directory:

./campus

The program loads its input files from the data/ directory by default.
To use a different data directory, provide the directory as a command-line argument:

./campus [data-directory]

Example:
./campus testdata/case1

# Directory Layout

include/ 
- CampusGraph.h
- DepartmentTree.h
- Facility.h
- FacilityManager.h
- HashTable.h
- RuleHelper.h

src/
- CampusGraph.cpp
- DepartmentTree.cpp
- Facility.cpp
- FacilityManager.cpp
- HashTable.cpp
- main.cpp
- RuleHelper.cpp

data/ 
- buildings.txt
- connections.txt
- facilities.txt
- departments.txt

README.txt
- Project purpose, build/run instructions, directory layout, module overview, hash table implementation, and graph representation.

CONTRIBUTIONS.txt
- Team member contributions and responsibilities.

design_document.txt
- Project design and implementation decisions.

test_results.txt
- Results of the required Milestone 1 and Final project testing.

.gitignore 
- Specifies files that are excluded from the Git repository


# Module Overview 
- **Facility / Facility Manager** - Represents campus facilities and manages facility data, including searching and category-based operations.
- **HashTable** - Stores facilities for efficient lookup using a hash table.
- **CampusGraph** - Represents campus buildings and their connections and supports graph operations such as BFS, reachability, shortest paths, and connectivity reporting.
- **DepartmentTree** - Represents the department hierarchy and supports tree operations, traversals, modifications, and statistics.
- **RuleHelper** - Provides helper functionality used for project operations and input processing.
- **main.cpp** - Loads project data and provides the final menu that integrates all project modules.

# Hash Function
The HashTable module uses a string-based hash function. It processes each character of the key by multiplying the current hash value by 27 and adding the character value. The resulting hash code is then taken modulo the hash table size to determine the bucket index.

# Collision Strategy
The hash table handles collisions using separate chaining. Each bucket stores a linked list of HashItem objects. When multiple keys map to the same bucket, additional items are added to that bucket's linked list.

# Graph Representation
The campus graph is represented using an adjacency list. The Graph class stores a vector of building nodes, and each Node stores a vector of pointers to its neighboring buildings. Buildings represent vertices and their connections represent edges. This structure is used for operations such as reachability, shortest paths, and connectivity reporting.
