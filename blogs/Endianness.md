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
    _endian._short = 0x1234;
    printf("%02x ", _endian.bytes.a);
    printf("%02x\n", _endian.bytes.b);
    return 0;
}


```

this prints

`34 12`
