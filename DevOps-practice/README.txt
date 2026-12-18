-----------------
sed
-----------------

sed is a stream editor. it is used to find, edit, replace, modify or delete text file without manually opening and editing it.
sed processes text and produces transformed output, -i modifies the original file

------------------
commands used
------------------
sed --version
vi sample.txt  
cat -n sample.txt              #Linux is an operating system
                                Welcome give access to servers
                                Docker runs applications in containers
                                Welcome give knowledge about networking
                                Kubernetes manages containers
                                Welcome give commands for automation
                                Python is used for scripting
                                Welcome give support to developers
                                Git helps manage source code
                                Welcome give training to interns 
                                
cp sample.txt before.txt       # creating a copy of sample.txt as before.txt
sed -i '5,$ {/welcome/Is/give/learning/g;}' sample.txt    # -i   --> save changes to the original file
                                                          # 5,$  --> start from line 5 and till the last line
                                                          # /welcome/I    --> I makes the pattern matche case-insensitive
                                                          # s/give/learning/g  --> s-substitute give word as learning g-replace all occurrences on each matching line
# output
1  Linux is an operating system
2  Welcome give access to servers
3  Docker runs applications in containers
4  Welcome give knowledge about networking
5  Kubernetes manages containers
6  Welcome learning commands for automation
7  Python is used for scripting
8  Welcome learning support to developers
9  Git helps manage source code
10 Welcome learning training to interns

diff -u before.txt sample.txt   # to display the differences

---------------------------
other practicing commands
----------------------------
sed '[address]command' filename    #sed command structure
                                   # address-which line should be selected
                                   # command- what changes should happen to those lines

 vi devops.txt
 
cat -n devops.txt   # Linux is an operating system
                      Docker manages containers
                      Welcome to DevOps training
                      Kubernetes manages applications
                      Server status is running
                      Welcome to cloud computing
                      Application deployment failed
                      System monitoring is important

 sed -n '3,6p' devops.txt     #  -n suppress automatic printing
                              #  3,6 selects line from 3 to 6
                              #  p - print selected lines

 sed '/Welcome/d' devops.txt   # d -delete matching lines    and display the lines without welcome
 sed 's/manages/runs/g' devops.txt   # replaces the word manages with the word runs
 sed '1,5s/is/was/g' devops.txt      # replaces the the word is with was only between the lines 1 to 5
 sed '4d' devops.txt                 # delete the 4th line from the output

 #with -i it changes the original file  without -i in the command it only modify the output displayed

--------------
awk
--------------

awk reads a file line by line. It checks each line for a specific word or pattern. If a line matches the pattern, it performs the action we specify, such as printing, searching or replacing text. It continues until all lines in the file are processed.

-----------------
commands used
-------------------
awk --version
cat sample.txt
awk '{print $1}' sample.txt            # prints only the first field
awk '/Welcome/ {print}' sample.txt     # searches for lines containing welcome and displays only the matching line
awk '{gsub(/give/, "learning"); print}' sample.txt   # Replaces every occurrence of give with learning in each line, gsub() performs global substitute


-----------
perl
------------
Perl is mainly used for text processing, searching, pattern matching and replacing text in files. It reads text line by line and performs operations such as finding words, replacing words, extracting information and modifying text automatically without manually opening and editing files

#perl referred on ai
-----------------
commands used
---------------
perl --version
perl -ne 'print' sample.txt   # Reads the file line by line and prints every line.
                              # -n processes the file one line at a time
                              # -e executes the Perl code provided in quotes.

perl -ne 'print if /welcome/i' sample.txt   # Searches for lines containing the word welcome
perl -pe 's/give/learning/g' sample.txt     # Replaces the word give with learning in every line





References
https://www.gnu.org/software/sed/manual/sed.html#sed-script-overview
https://www.gnu.org/software/gawk/manual/gawk.html#toc-Getting-Started-with-awk
