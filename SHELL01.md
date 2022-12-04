### EX01
1. Create and edit a new file named **print_group.sh** </p>
$vim print_group.sh</p>

```
#! /bin/sh</p>
id -G -n $FT_USER | tr " " "," | tr -d "\n" </p>
```

2. Create the environment variable FT_USER=demon </p>
3. Check the value of the variable -> $echo $FT_USER </p>
4. Once it is created we can use the scrip to find out the name of the groups in which this user is active. </p>
   That is the use of the command id. It is also possible to find the same information with the command `group`.



### EX02

### EX03

### EX04

### EX05

### EX06

### EX07

### EX08

### EX09