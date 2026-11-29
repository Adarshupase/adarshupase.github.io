```c
struct endian
{
   unsigned short _short;
   union {
     unsigned char a;
     unsigned char b;
   } bytes;
};
int main()
{
    struct endian _endian;
    endian._short = 0x1234;
    printf("%02x ", endian.bytes.a);
    printf("%02x\n", endian.bytes.b);
    return 0;
}


```

this prints

`34 12`
