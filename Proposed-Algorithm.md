<b>/* Compression algorithm for Lempel Ziv Bit Masking Hidden Markov (LZBMHM) */</b>
<br><br>
Begin<br>
// Step 1: inputs sent<br>
// Step 2: dictionary based<br>
if(contents exist)<br>
 output(index(word length, next symbol from the input)<br>
 continue<br>
else<br>
 no input found<br>
 exit<br>
// Step 3: bitmasking<br>
Begin<br>
 // Step I: mask patterns<br>
  Begin<br>
   SlidingMask1=1ms; SlidingMask2=2ms; FixedMask1=1mf; FixedMask2=2mf<br>
   CompressionRatio=100<br>
   for each mask m1 in (1ms, 2ms, 1mf, 2mf)<br>
    for each mask m2 in (1ms, 2ms, 1mf, 2mf)<br>
     compress=use with [m1,m2]<br>
     if(compress < CompressionRatio)<br>
      then CompressionRatio=compress<br>
      SlidingMask1=m1; SlidingMask2=m2<br>
     endif<br>
    endfor<br>
   endfor<br>
   return SlidingMask1, SlidingMask2<br>
  End<br>
 // Step II: bitmask dictionary<br>
  Begin<br>
   // Step a: Graph representation<br>
    G=(V,E)<br>
    for each node(V) is an unique number<br>
     where edge(E) represents bitmask that matches nodes<br>
    endfor<br>
   // Step b: Allocating to nodes and edges<br>
    /* Frequency are bit savings present in nodes */<br>
    /* Masks are bit savings from the edges */<br>
   // Step c: Calculating the bit savings distribution of all nodes<br>
   // Step d: Selection of the best node N<br>
   // Step e: Remove N from G and insert into dictionary<br>
   for each node N1 in G that is connected to N<br>
    if(N1 < threshold)<br>
     then remove N1 from G<br>
    endif<br>
   endfor<br>
   // Step f: Repeat steps c to e until dictionary gets full or G gets empty<br>
   return dictionary<br>
  End<br>
 End<br>
// Step 4: Compressed Code<br>
  // Conversion into compressed code from linear transformation, vector quantization and hidden markov<br>
End<br>
