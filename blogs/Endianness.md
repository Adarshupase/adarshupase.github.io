Endianness decides how address and integer values are stored in memory. most of the computer systems store the data using little indian format.
with the most significant byte first. While in big endian format least significant byte is stored first byte. 

Like for example if we have a hexadecimal value `0x1234` this is stored in the memory as (assume 32 bit systems).
0x00aabcde: 0x34 0x12

IN this C program we have a union which can either store a 16 bit short or two 8 bit unsigned char so when we write to that memory location we can actually see how these bytes are stored by accessing the char data types the first char `a` is the lsb here.

```c
union endian
{
   unsigned short _short;
   struct {
     unsigned char a;
     unsigned char b;
   } bytes;
};
int main()
{
    struct endian _endian;
    _endian._short = 0x1234;
    printf("%02x ", _endian.bytes.a);
    printf("%02x\n", _endian.bytes.b);
    return 0;
}


```

this prints

`34 12`

courtesy: *UNIX NETWORK PROGRAMMING: Vol 1*, **Richard Stevens**
