This page will discuss main()'s functionality.

Main's job will be to organize overall program execution.  

Big Picture:  
- When the program is first executed, main() will [readFile()](../wiki/readFile()) a default input file
  - we can do this later upon explicit request from user from a specified file, this would be the same method

- main() will then process the read lines into the data storage structures

- main() then calls upon the menu manager which will handle user control. (will be linked when page is created)

- Lastly, main() saves data from the structures to default file before exiting.
  - we need to discuss if this is appended or overwritten
  - in case of overwritten do we use this file as default input file next time?  

The following code is an example and not tested:

```c++
main() {
  
    vector<string> fileLines; // might need to replace with our own linked list template   

    int[] *hashtable = NULL;  

    bst primary, secondary;  

    readFile("defaultFile.txt", fileLines);  

    processLines(fileLines, hashtable, primary, secondary);  
    // or processLines(readFile("defaultFile.txt"), hashtable, primary, secondary);

    mainMenu(hashtable, primary, secondary);  

    saveFile("defaultOutputFile.txt", primary); // or secondary or hash, however we prefer for default storage  

    if (hastable !=NULL) delete hashtable;  
    // destructors for bsts are called upon exit  
}  
```

Back to [Design](../wiki/Program-Design).