### EX00. 
#### Exercise 01 : testShell00. 


### EX01. 
#### Exercise 01 : testShell00. 



### EX02. 
#### Exercise 02 : Oh yeah, mooore...

1. Create all folder and files. 
```
$mkdir test0 test2
$touch test1 test3 test4 test5
```
2. Create a symbolic link between a file test6 ----> test0 (folder)
```
$ln -s test0 test6
```
* -s Create a symbolic link.

3. Create hard link in test3 test5. 
```
$ ln -f test3 test5
```
4. Modify all permisions.
```
$chmod 715 test0
$chmod 714 test1
$chmod 504 test2
$chmod 404 test3
$chmod 641 test4
$chmod 404 test5
$chmod -h 777 test6
```
5. Update all Dates. 
```
$touch -t '202206012047' test0
$touch -t '202206012146' test1
$touch -t '202206012245' test2
$touch -t '202206012344' test3
$touch -t '202206012343' test4
$touch -t '202206012344' test5
$touch -h -t '202206012220' test6
```
6. Finally we need to create the tar file. 
```
$ tar -cf exo.tar
```

* [Solution](https://github.com/PoolNovember2022/piscina42Nov22/tree/main/shell00/ex02)

### EX03. 
#### Exercise 03 : SSH me!

1. Generate both keys, public and private. 
```
$ssh-keygen -t rsa
```
2. Copy the **id_rsa.pub** to the folder whit the name **id_rsa_pub**. 


### EX04. 
#### Exercise 04 : midLS

* In a midLS file, place the command line that will list all files and directories in your current directory (except for hidden files or any file that starts by a dot - yes, that includes double-dots), separated by a comma, by order of modification date. Make sure the directory’s names are followed by a slash character.

1. Create and edit the file. 
```
$vim midLS
```
2. Edit the file. 
```
ls -ptm
```
* -p      Write a slash (`/') after each filename if that file is a directory. 
* -t      Sort by time modified (most recently modified first) before sorting the operands by lexicographical order. 
* -m      Stream output format; list files across the page, separated by commas. 

### EX05.
####  Exercise 05 : GiT commit. 
* Create a shell script that displays the ids of the last 5 commits of your git repository.

1. Create a file **git_commit.sh**. 
```
$vim git_commit.sh
```
2. Edit the file. 
```
#! /bin/sh
git log -5 --format="%H"
```
3. This will show us the last 5 id's in the repository. 


### EX06. 
#### Exercise 06 : gitignore. 




### EX07.
####  Exercise 07 : diff. 

* This exercise requires the use of two shell command lines `diff` and `patch`. 
* Furthermore, there is a folder named **resources** with two files in it: **a** and **b**. Those files are needed in order to finish the exercise.
* The reason to work with those commands is to become familiar with them in order to check the files and see all the possible changes there have. Those changes are organized in a file created with the output of the diff command.
* These output can be use to create the file that has been changed.
* Check this link for more information. [ here.](https://www.pair.com/support/kb/paircloud-diff-and-patch/)

#### Steps
1. Get the difference between both files **a** and **b**.
```
$diff a b > sw.diff
```
2. Create a copy of the file **a** to **a1**.
```
$cp a a1
```
3. Build a parched file **a1** using the **sw.diff** file.
```
$patch a1 < sw.diff
```
#### NOTE: In case we are dealing with very large files, the use of the sw.diff could be more productive and faster when we need to create a new file with the updates.


### EX08. 
#### Exercise 08 : clean. 

* In a file called clean place the command line that will search for all files - in the current directory as well as in its sub-directories with a name ending by ~, or a name that start and end by #. 
* The command line will show and erase all files found. 
* Only one command is allowed: no ’;’ or ’&&’ or other shenanigans. 

1. Create and edit a new file named **clean**. 
$vim clean.

```
find . -type f \( -name "#*#" -or -name  "*~" \) -print -delete
```
* Option 2. 
```
find . -type f -name "#*#" -print -delete -or -type f -name "*~" -print -delete
```
2. [Solution](https://github.com/PoolNovember2022/piscina42Nov22/blob/main/shell00/ex08/clean)

### EX09. 
#### Exercise 09 : Illusions, not tricks, Michael...  

* Create a magic file called **ft_magic** that will be formatted appropriately to detect files of 42 file type, built with a "42" string at the 42nd byte.

1. Create the magic file to fit into de exercise demands.
2. **$vim ft_magic**. 
```
41			string 42			42 file
!:mine test/42fileIS
```
```
41  string  42   42 file
└┬┘ └─┬──┘ └─┬┘ └──┬───┘
 │    │      │     └────────── Message
 │    │      └──────────────── Test
 │    └─────────────────────── Type
 └──────────────────────────── Offset
```
3. Create a file to check if the magic file would works properly. It is possible do it whit python. 
```
$echo -n $(python -c 'print "@"*41 + "42"') > testing_magic 
```
4. Now it is use the command **file** to check the file that we have just created.
```
$file -m ft_magic testing_magic
```
5. It is also possible to build a compiling file using our ft_magic that has been just created. 
```
$file -C -m ft_magic
```
6. And then use the compile file **ft_magic.mgc** to search all the files with the same characteristics. This command will show the test **42 file** if a specific file is found.
```
$file -m ft_magic.mgc *
```
7. On the other hand , if the mime type is used, the **42fileIS** will be printed in the terminal.
```
$file --mime-type -m ft_magic.mgc
```
