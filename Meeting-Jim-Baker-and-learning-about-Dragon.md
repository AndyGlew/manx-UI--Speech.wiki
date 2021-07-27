At some  fairly early point during the life of the P6 project,  while I was working   on the packed SIMD vector instructions that eventually became MMX,  I had the honor of visiting Dragon Systems and meeting Jim Baker (and possibly also Janet and Joel Gould).

I remember vividly  how I described instructions that operated on 8 bit values  packed into 32 or 64-bit scalar registers, 
asked if Dragon  would like a dot product or sum reduction,
and Dr Baker replied (paraphrased) "Of course! Also, how about counting the number of set bits in a word?"

My ears,  perked up and I jumped at this!   

Counting the number of set bits, a.k.a. population count or POPCNT,  
at the time was widely to considered to be "The NSA Instruction".
It was said that the NSA (US National Security Agency)  always insisted that this instruction be in any supercomputer,
but nobody understood why  outside of those  who had  Top Secret security clearances.
There were no public benchmarks that used it.

Dr. Baker explained that population count was just evaluating a distance metric in one bit precision.
Doh! Hamming Distance = POPCNT( V1 xor V2 ).
Or  single bit precision dot product = POPCNT( BitVecVal & BitVecCoeff )
in much the same way as a normal dot product = SUM( Value[i] * Coeff[i] )
and so on.

Dr. Baker explained  that recognition problems such as Dragon speech recognition 
were a search process
starting off in the low precision to quickly eliminate many poor matches
and then  using higher precision for  the better eventual matches.

From his point of view there was nothing fundamental about the precision used.
It was just a performance trade-off.

Microprocessors of that generation usually did not have POPCOUNT instructions,
and might take 32 or more cycles/instructions to implement POPCOUNT.
Usually that meant that it was more efficient to compute  in 8-bit or higher precision.

But if POPCOUNT were made cheap, e.g. a single cycle instruction, the trade-off changed.
Just as the trade-off changed with packed SIMD vectors of 8 or 16 bit data.

Note: the trade-off did not necessarily mean that  single cycle POPCOUNT would always be  the best approach.
The trade-off depends on the distribution of patterns, and so on.

TBD:  Elaborate on this topic in my [https://github.com/AndyGlew/comp-arch.net/wiki](Computer architecture wiki)



