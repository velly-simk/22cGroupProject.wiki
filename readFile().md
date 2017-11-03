readFile()'s job is to open a text file and collect its contents into a linked list to be processed later, it does not
do any processing of the data itself.

two ways this can be done  

```c++  
bool readFile(const string &fileName, vector<string> &lines)  
```

or  

```c++  
vector<string> readFile(const string &fileName);  
```

vector can be replaced with custom linked list template if needed

V.S. recommends 2nd approach, does not require a vector to do its job, can be used like
```c++    
processLines(readFile(filename), hash, bs1, bs2);  
```
However error checking will be simplified and reasons as to why the vector created by readFile() to be empty will be unknown without error throw.  

Choice of approach is left to whoever takes on the task.

back to [Design](../wiki/Program-Design)