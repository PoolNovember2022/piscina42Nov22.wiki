### EX01. 
#### Exercise 01 : print_groups. 

1. Create and edit a new file named **print_group.sh**. 
```
$vim print_group.sh
```
```
#! /bin/sh 
id -G -n $FT_USER | tr " " "," | tr -d "\n" 
```

2. Create the environment variable FT_USER=demon. 
3. Check the value of the variable -> $echo $FT_USER. 
4. Once it is created and checked, we can use the scrip to find out the name of the groups in which this user is active. That is the use of the command `id`. It is also possible to find the same information with the command `group`, however it is not requested in the exercice.
5. [Solution](https://github.com/PoolNovember2022/piscina42Nov22/blob/main/shell01/ex01/print_groups.sh). 



### EX02. 
#### Exercise 02 : find_sh. 

* Write a command line that searches for all file names that end with ".sh" (without quotation marks) in the current directory and all its sub-directories. It should display only the file names without the .sh

1. Create and edit a new file named **find_sh.sh**. 
```
$vim find_sh.sh.
```
```
#! /bin/sh
find . -type f -name "*.sh" -exec basename {} .sh \;
or
$find . -type f -name "*.sh" -exec basename -s .sh {} \;
```
* find everything type files whit an extension of .sh. 
* -exec utility [argument ...] ;
             True if the program named utility returns a zero value as its exit status.  Optional
             arguments may be passed to the utility.  The expression must be terminated by a semi-
             colon (``;'').  If you invoke find from a shell you may need to quote the semicolon if
             the shell would otherwise treat it as a control operator.  If the string ``{}''
             appears anywhere in the utility name or the arguments it is replaced by the pathname
             of the current file.  Utility will be executed from the directory from which find was
             executed.  Utility and arguments are not subject to the further expansion of shell
             patterns and constructs. 
* -exec utility [argument ...] {} + Same as -exec, except that ``{}'' is replaced with as many pathnames as possible for each invocation of utility.  This behaviour is similar to that of xargs(1).
* basename, dirname -- return filename or directory portion of pathname
* More info about the use of the find -exec [link](https://linuxhandbook.com/find-exec-command/)

2. [Solution](https://github.com/PoolNovember2022/piscina42Nov22/blob/main/shell01/ex02/find_sh.sh). 


### EX03. 
#### Exercise 03 : count_files

* Write a command line that counts and displays the number of regular files and directories in the current directory and all its subdirectories. It should include ".", the starting directory.

1. Create and edit the file **count_files.sh**. 
2. Edit the file. 
```
!# /bin/sh
find . | wc -l | tr -d " "
```

### EX04. 
#### Exercise 04 : MAC. 
* Write a command line that displays your machine’s MAC addresses. Each address must be followed by a line break.

1. `ifconfig` stands for "interface configuration." It is used to view and change the configuration of the network interfaces on your system. 
2. Create and edit file **mac.sh**
```
#! /bin/sh
ifconfig | grep ether | awk '{print$2}'
or
$ifconfig | grep ether | tr -d '[:blank:]' | tr -d 'ether'
```

* awk - pattern-directed scanning and processing language
* In this case, as the ifconfig output is setup in 2 columns. 
```
        ether 18:7e:b9:08:7a:b6
	ether 36:7d:da:25:79:db
	ether 14:7d:da:25:79:db
	ether 82:bd:63:65:2c:00
	ether 82:bd:63:65:2c:01
```
* We can use the command awk {print $2} to print the second column.    
```
18:7e:b9:08:7a:b6
36:7d:da:25:79:db
14:7d:da:25:79:db
82:bd:63:65:2c:00
```
* [link](https://geekland.eu/uso-del-comando-awk-en-linux-y-unix-con-ejemplos/)

* [Solution](https://github.com/PoolNovember2022/piscina42Nov22/blob/main/shell01/ex02/find_sh.sh)

### EX05. 
#### Exercise 05 : Can you create it ?
* Create a file containing only "42", and NOTHING else. 

1. Created and edit the file **"\?$*’MaRViN’*$?\"**
```
$echo -n 42 > \"\\\?\$\*\'MaRVin\'\*\$\?\\\"
```
##### Explanation
* **Double your** \ , like this: \\, so that your shell does not interpret the backslashes from your filename as escape characters.
* **Escape** " and ', like this: \", \', so that your shell interprets the double quotes as part of the filename.
* **Escape** $, like this: \$, otherwise your shell will think you're using [a variable](http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-5.html).
* **Escape** ? and *, like this: \?, \*, to prevent [filename expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html).

### EX06. 
#### Exercise 06 : Skip

* Write a command line that displays one line out of two for the command ls -l, starting from the first line. 

1. Created and editing file **skip.sh**. 
```
$vim skip.sh. 
```
2. Edit file. 
```
#! /bin/sh
ls -l | awk "NR%2==1"
```
NR = Count of line. 

%2 = Modulo de 2. 

== 1 -> valores impares. 


### EX07. 
#### Exercise 07 : r_dwssap

* Write a command line that displays the output of a **1 ->** `cat /etc/passwd` command, **2 ->** removing comments, **3 ->** every other line starting from the second line, **4 ->** reversing each login, **5 ->** sorted in reverse alphabetical order, **6 ->** and keeping only logins between FT_LINE1 and FT_LINE2 included, **7 ->** and they must separated by ", " (without quotation marks), **8 ->** and the output must end with a ".".  
1. Created and edit file **r_dwssap.sh**.  
2. Editing file
```
#! /bin/sh
   **1 ->**        **2 ->**       **3 ->**            **4 ->**       **5 ->**     **6 ->**        **7 ->**         **8 ->**
cat /etc/passwd | sed '/^#/d' | awk "NR%2==0" | awk -F ":" '{print$1}' | rev | sort -r | sed -n "$FT_LINE1,$FT_LINE2 p" | tr '\n' ',' | sed 's:,:, :g' | sed 's:, $:.:' | tr -d '\n' 
or
   **1 ->**        **2 ->**       **3 ->**            **4 ->**       **5 ->**     **6 ->**        **7 ->**         **8 ->**
cat /etc/passwd | grep -v "#" | sed -n 'n;p' | cut -f 1 -d : | rev | sort -r | sed -n "$FT_LINE1,$FT_LINE2 p" | tr '\n' ',' | sed 's:,:, :g' | sed 's:, $:.:' | tr -d '\n'
or
  **1 ->**      **2 ->**        **3 ->**           **4 ->**       **5 ->**     **6 ->**        **7 ->**         **8 ->**
cat /etc/passwd | sed '/^#/d' | awk "NR%2==0" | awk -F ":" '{print$1}' | rev | sort -r | awk 'NR >= ENVIRON["FT_LINE1"] && NR <= ENVIRON["FT_LINE2"]' | tr '\n' ',' | sed 's:,:, :g' | sed 's:, $:.:' | tr -d '\n'
```
* grep -v "#" -> Selected lines are those not matching any of the specified patterns.
* sed -n 'n;p' -> -**n** suppresses all output that isn't explicitly printed. **'p;n'** is the sed script to run on each input line. The semicolon is a separator between two commands, **p** and **n**. **p** prints the current line, without moving to the next line. **n** moves to the next line without printing anything.
* sed -n "$FT_LINE1,$FT_LINE2 p" -> Print all the lines between both values. Note: Be sure to declare and assigned both variables. 
* sed 's:,:, :g' -> Replace the ',' between words -> foo,foo1 to foo, foo1.  
* sed 's:, $:.:' -> Replace the las ',' for a '.'  -> foo, to foo.  

* [Sed](https://geekland.eu/uso-del-comando-sed-en-linux-y-unix-con-ejemplos/)

* [Solution](https://github.com/PoolNovember2022/piscina42Nov22/blob/main/shell01/ex07/r_dwssap.sh)

### EX08. 
#### Exercise 08 : add_chelou

* Write a command line that takes numbers from variables FT_NBR1, in ’\"?! base, and FT_NBR2, in mrdoc base, and displays the sum of both in gtaio luSnemf base.

1. It is need to translate all the bases in numbers. We have three bases:

#### Table of bases

|          Base           | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C |
|:-----------------------:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|          '\\"?!         | ' | \ | " | ? | ! |   |   |   |   |   |   |   |   |
|          mrdoc          | m | r | d | o | c |   |   |   |   |   |   |   |   |
|      gtaio luSnemf      | g | t | a | i | o |   | l | u | S | n | e | m | f | 

2. As per sample provided, we have:  
   * FT_NBR1= \\'?"\\"'\\  -->  which is equal to 10321201 in base 5. 
   * FT_NBR2= rcdmddd   -->  which is equal to 14120222 in base 5. 
3. If we add both numerical values, 10321201<sub>5</sub>+ 14120222<sub>5</sub> = 24441423<sub>5</sub>
4. Now it is necessary to convert the value in base 5 to a number whit a different base, 13 in our case.
5. 24441423<sub>5</sub> -->> is equal to -->> 82671<sub>13</sub>.  
6. Finally, we need to replace the value of the numbers for the letters and get our answer: 82671<sub>13</sub> = Salut
* [Calculadora de Base](https://www.calc.guru/es/calculators/math/base-calculator/#google_vignette)
* [Conversor de Base](https://wims.univ-cotedazur.fr/wims/es_tool~number~baseconv.es.html)

### Script
1. Created and edit file **add_chelou.sh**.  
2. Editing file
```
#!/bin/sh

echo $FT_NBR1 + $FT_NBR2 | tr "'"'\\\"\?\!' 01234 | tr 'mrdoc' 01234 | sed 's/^/obase=13; ibase=5;/' | bc | tr 0123456789ABC 'gtaio luSnemf'
```

* echo $FT_NBR1 + $FT_NBR2
* tr "'"'\\\"\?\!' 01234. -->> Transforms ' in 0, \ in 1, " in 2, ? in 3 y ! in 4.
* tr 'mrdoc' 01234. -->> Transforms m=0, r=1, d=2, o=3, c=4
* sed 's/^/obase=13; ibase=5;/' -->> Instructions to use with the calculator, output base and input base. It will recive the next parameters: 
```
obase=13; ibase=5; 10321201 + 14120222
```
Finally whit the calculator stdout we can translate the result using the tr function: 

* bc -->> Calculator
* tr 0123456789ABC 'gtaio luSnemf' -->> Finally, whit the calculator stdout we can translate the result using the tr function. 

#### Checking the script. 
```
$FT_NBR1='\'"'"'?"\"'"'"'\' FT_NBR2=rcrdmddd ./add_chelou.sh
```

* [Solution](https://github.com/PoolNovember2022/piscina42Nov22/blob/main/shell01/ex08/add_chelou.sh)