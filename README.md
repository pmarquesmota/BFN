# The BFN (Big, Fine Number) text interchange format

This proposal documents a new text format for numbers. As stated in the [Project Gutenberg philosophy](https://www.gutenberg.org/about/background/history_and_philosophy.html): "The reason for this is that 99% of the hardware and software a person is likely to run into can read and search these files.".

## Format description

For example, the BFN of -PI is of the form 

H1 - I1 3 D11 141_592_653 


There are 3 fields, \n separated, each of which is in a [TLV format](https://en.wikipedia.org/wiki/Type%E2%80%93length%E2%80%93value):
* H is the header. Currently, it stores the minus sign
* I is the integer part, the thousands being separated by _
* D is the decimal part, the thousands being separated by _
The number is then ended by \r\n\r\n

An implementation MAY restrict the size of the BFN to 64 bytes, or 512bits, which can be handled by the AVX-512 CPU instructions. In this case, the following sizes then MUST then apply:  
* H is 1 digit wide, up to 5 alphanumerical letters
* I is 2 digits wide, up to 21 alphanumerical letters
* D is 2 digits wide, up to 21 alphanumerical letters

```
H5 ... I21 ... D21 ...\r\n\r\n  
3   5 1 4  21 1 4  21  4  
9       26      29  
```
