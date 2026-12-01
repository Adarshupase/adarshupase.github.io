As the famous saying goes C has an advantage that it does exactly 
what you say and the disadvantage is **it does exactly what you say**.

let's see a basic example of reading and writing into files.
This is very important on UNIX Systems because everything is a file.
In order to do anything with a file you need to `open` it first. the open 
system call (we are talking about the libc wrapper) gives you a file descriptor which 
you can then use to read/write to your file.

Let's take an example. 
I want to create a file named SECRET_FILE to store some secret data (well if they break RSA nothing
is safe so, No point in encrypting)
So as a certified cnile i use `man open`. and without much reading I see `O_CREAT` flag is used 
to create files if they don't exist. 
```c
/*
Headers
*/

int main()
{
    int fd;
    const chat *fileName = "SECRET_FILE";
    fd = open(fileName, O_CREAT);
    if (fd == -1) {
      perror("open");
      exit(1);
    }
    printf(%d\n", fd);
    return 0;
}

```
Now if i run it I get 

`3`

(0 for stdin, 1 for stdout, 2 for stderr) now the
remaining least number is 3 so we get 3 well that worked perfectly.

Let's open the file in vim and start typing secret stuff.


