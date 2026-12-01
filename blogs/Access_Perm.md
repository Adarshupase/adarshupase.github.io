As the famous saying goes C has an advantage that it does exactly 
what you say and the disadvantage is **it does exactly what you say**.

let's see a basic example of reading and writing into files.
This is very important on UNIX Systems because everything is a file.
In order to do anything with a file you need to `open` it first. the open 
system call (we are talking about the libc wrapper) gives you a file descriptor which 
you can then use to read/write to your file.

Let's take an example. 
I want to create a file named SECRET_FILE to store some secret data.
So as a certified C programmer i use `man open`, and without much reading I see `O_CREAT` flag is used 
to create files if they are not already there I cal. my open with this flag. 
```c
#include <sys/stat.h>
#include <fcntl.h>
#include <sys/types.h>
#include <stdio.h>
#include <stdlib.h>


int main()
{
    int fd;
    const char *fileName = "SECRET_FILE";
    fd = open(fileName, O_CREAT);
    if (fd == -1) {
        perror("open");
        exit(1);
    }
    printf("%d\n", fd);
    return 0;
}
```
Now if i run it I get 

`3`

(0 for stdin, 1 for stdout, 2 for stderr) now the
the smallest number after 2 is 3 so we get 3 for the file descriptor well that worked perfectly.

Let's write some stuff into this file .
```bash
adarshsu@ubuntu:~/open_example$ echo "SUPER_SECRET_STUFF" > SECRET_FILE
-bash: SECRET_FILE: Permission denied
adarshsu@ubuntu:~/open_example$
```

Oh Wait, Wait what happened i just created the file with no errors why i'm getting permission denied. Let's see what permission out file has. 

```bash
adarshsu@ubuntu:~/open_example$ ls -l SECRET_FILE
-r-Sr-x--T 1 adarshsu adarshsu 0 Dec  1 23:46 SECRET_FILE
adarshsu@ubuntu:~/open_example$
```
Let's read the permission 

USER : r (read) S (setuid bit - Ignore it for now) 

GROUP  x (execute)

OTHERS: T (No idea) 

Now this happened because open call expects additional file creation flags if we are using O_CREAT now this should be the 3rd argument to our function which we didn't supply C being C does what it's specified 
to do it takes that third input from whatever the ABI designer decided. 
So on my machine this argument is supplied from the rdx register. now whatever was there in the rdx register when you called open will set the permission for you which corresponded to out output from the ls -l.



