### EX00. 

### EX01. 

### EX02. 

### EX03. 

### EX04. 

### EX05. 

### EX06. 

### EX07. 

### EX08. 
#### Exercise 08. 
* In a file called clean place the command line that will search for all files - in the current directory as well as in its sub-directories with a name ending by ~, or a name that start and end by #. 
* The command line will show and erase all files found. 
* Only one command is allowed: no ’;’ or ’&&’ or other shenanigans. 

1. Create and edit a new file named **clean**. 
$vim clean.

```
find . -type f \( -name "#*#" -or -name  "*~" \) -print -delete
```
2. [Solution](https://github.com/PoolNovember2022/piscina42Nov22/blob/main/shell00/ex08/clean)
### EX09. 