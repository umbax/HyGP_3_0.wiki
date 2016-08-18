# Main HyGP classes

**`Node`**  
Base class defining the atomic entity composing a syntax tree, from which Binary_Node, Unary_Node, Terminal_Var, Terminal_Const classes are derived. These derived classes are needed to allow syntax trees to represent mathematical expressions: 
- Binary_Node is used to code binary functions (FB),
- Unary_Node for unary functions (FU),
- Terminal_Var for variables (TV),
- Terminal_Const for numerical coefficients (TC)

Each Node class stores pointers to other Node classes, so links between nodes can be established and syntax trees built. Each link has to be defined upwards and downwards: upwards to the “parent” node for which the current node is an argument,
and downwards to define the arguments of the current node. For example Binary_Node has a pointer to the parent node and two pointers to the nodes defining the two arguments of its function. To ease legality checks in the syntax trees
and to account for different numbers of downwards links, most of the methods for the base Node class are virtual, and specifically defined in the derived classes (for example the destructor or the node counter).

The top node of the tree, also called _root node_, is always assumed to be a binary function (Binary_Node). This assumption, inherited from Hollick and Kuhlmann (1995), does not reduce the variety of mathematical expressions that can be represented through a syntax tree.

**`Population`**  
Class containing the arrays of the addresses (pointer arrays) of the individuals that define the GP population. Instead of inserting and removing numerical coefficients from the individuals each generation, it was opted for keeping two lists
of addresses, one corresponding to individuals without numerical coefficients and the other one to individuals with numerical coefficients. All the methods required for population random generation, population genetic modification (crossover and mutation), individual fitness evaluation, population sorting and termination criterion
assessment were also implemented here.

**`RunParameters`**  
It stores all the parameters required to set up a HyGP experiment (set of independent runs/evolutions), except the primitives (variables and functions), the building data set provided by the user or any additional data set to be used for problem specific knowledge exploitation.

**`ProblemDefinition`**  
It stores the primitives (variables and functions), the building data set provided by the user and any additional data set to be used for problem specific knowledge exploitation. A method for splitting the building data set and declaring which data subset has to be used for HyGP individual tuning and fitness evaluation is here implemented, as well as a simple method to compute statistical data on the building data set. All the functions required for variable initialisation are also contained in ProblemDefinition.

**`Reporter`**  
Class containing all the methods used to print results to file.


**References**
- M. Hollick and H. Kuhlmann, "_Genetic programming in C/C++_", CSE99/CIS899 final report, Computer and Information Science department, University of Pennsylvania, Philadelphia, USA, 1995 (code downloadable from http://www.cis.upenn.edu/ hollick/genetic/paper2.html)
