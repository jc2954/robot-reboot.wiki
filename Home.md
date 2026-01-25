## Week 1

[Try command line](https://learnpythonthehardway.org/book/appendixa.html)

**Linux/Mac**
pushd, popd, less, cat, xargs, find, grep, aprops, export

find /tmp -name '*.tmp' -print0 | xargs -0 rm (This uses the -0 option to safely handle filenames that contain spaces or special characters.)  
echo dir1 dir2 dir3 | xargs -I {} cp file.txt {} (This command copies file.txt to dir1, dir2, and dir3 sequentially.)



**Powershell**
more, type, forfiles, dir -r, select-string, help, help-crt, set, runas

**More command**
cut, tr, wc, curl, sort - ~adsf$ more robot.txt | cut -d ' ' -f 2 >> robot2.txt

