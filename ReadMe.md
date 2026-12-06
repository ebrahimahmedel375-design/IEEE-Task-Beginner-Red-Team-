what’s the purpose of IP and DNS ? 
1. IP: for determine what is sender address and the destination "reciever"
2. DNS: for make it easy to reach the service without needing to save all this IP addresses 

Summarize commands and their respective functionalities
1. ls: list files and directories and if you add -a, it will appear all files and if you add -l, it will appear in organized list
2. cd: change current directory for example: cd /home/student
3. pwd: print current directory 
4. touch: create file for example: touch file.txt 
5. cp: copy files for example: cp file.txt file1.txt
6. mv: move files for example: mv file.txt file1.txt
7. mkdir: make directory for example: mkdir test
8. rmdir: remove empty directory for example: rmdir test
9. rm: remove files or non-empty directory for example: rm file.txt
10. cat: print file content for example: cat file.txt
11. head: display first 10 lines from file or you can control number of lines appear for example: head file.txt or head -n 3 file.txt
12. tail: display last 10 lines from file or you can control number of lines as head in addition you can monitoring the file by add -f, for example: tail file.txt or tail -n file.txt or tail -f file.txt
13. less: display text in one screen and you need to press enter to continue for example: less file.txt
14. sort: sort content in the file for example: sort file.txt
15. uniq: remove duplicated line that follow each other so you should use sort first for example: sort file.txt -> sort.txt && uniq sort.txt
16. stat: display information about file for example: stat file.txt
17. nano: open text editor
18. ln: create hard link that refer to file content directly but if you add -s, you will creat soft link that refer to file and affect if you delet this file for example: ln hard.txt or ln -s soft.txt -> file.txt
19. find: search for file name for example: find/ -name *.txt
20. ps: display running process and to limit for needed you can add aux
21. kill: kill process by using process ID that you can find by use ls -l  
22. whami: display current user
23. passwd: change your passward
24. lsof: display list of opened files and you can limit for needed by using -i
25.  ifconfig: display network information
26. ping: test network connection
27. netstat: display network connections for needed connections you can add -antp
