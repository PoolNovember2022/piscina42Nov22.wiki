### EX01. 
#### Exercise 01 : print_groups. 

1. Create and edit a new file named **print_group.sh**. 
$vim print_group.sh. 

```
#! /bin/sh 
id -G -n $FT_USER | tr " " "," | tr -d "\n" 
```

2. Create the environment variable FT_USER=demon. 
3. Check the value of the variable -> $echo $FT_USER. 
4. Once it is created and checked, we can use the scrip to find out the name of the groups in which this user is active. That is the use of the command `id`. It is also possible to find the same information with the command `group`, however it is not requested in the exercice.
5. [Solution](https://github.com/PoolNovember2022/piscina42Nov22/blob/main/shell01/ex01/print_groups.sh)



### EX02. 
#### Exercise 02 : find_sh. 


1. Create and edit a new file named **find_sh.sh**. 
$vim find_sh.sh.

```
#! /bin/sh
find . -type f -name "*.sh" -exec basename {} .sh \;
```

### EX03. 
#### Exercise 03 : count_files



### EX04. 
#### Exercise 04 : MAC. 



### EX05. 
#### Exercise 05 : Can you create it ?



### EX06. 
#### Exercise 06 : Skip




### EX07. 
#### Exercise 07 : r_dwssap


### EX08. 
#### Exercise 08 : add_chelou





