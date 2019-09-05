unsigned int swapBits(unsigned int x)
{
    // Get all even bits of x  
     unsigned int even_bits = x & 0xAAAAAAAA;
     printf("\n the even bit is %d ", even_bits);
   // Get all odd bits of x  
     unsigned int odd_bits = x & 0x55555555;
     printf("\n the odd bit is %d ", odd_bits);
     even_bits >>= 1; // Right shift even bits  
     odd_bits <<= 1; // Left shift odd bits  
     return (even_bits | odd_bits); // Combine even and odd bits  
 }

 int main()
 {
        unsigned int x = 04;
        printf(" after swapping %d  \n", swapBits(x));
        return 0;
 }
