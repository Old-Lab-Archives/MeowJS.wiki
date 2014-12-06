<b>(i) Addressing and Analyzing the Existing algorithms and limitations:-</b><br><br>
<b>1. LZ77:-</b><p>
It is a sliding window technique where the dictionary consists of a set of fixed length phrases from a window into the previously processed text. This algorithm uses "lookahead buffer" and "search buffer". The lookahead buffer is filled with the first symbols of the data that has to be encoded, whereas the search buffer is filled with pre-defined symbols of the input alphabet. We dig the code starting from the search buffer and then to the lookahead buffer.
Since LZ77 faced the drawbacks in strings replacement, So LZSS had to grab the place of LZ77.</p>
<b>2. Lempel Ziv Storer Szymanski (LZSS):-</b><p>
LZSS (Lempel Ziv Storer Szymanski) is termed as "a dictionary encoding technique that attempts to replace a string of symbols with reference to a dictionary location of the same string''.</p>
Comparison of LZSS over LZ77:-<p>
 In LZ77, the phrases in the text window were stored as a single contiguous block of text. LZSS stores text in contiguous manner, but it creates an additional data structure that improves on the organization of the phrases.
 At each phrases passes out to lookahead buffer and into encoded portion of the text windows in LZ77. The same followed in LZSS, but it adds the phrase to a tree structure which is a binary search tree. The savings are created by using the tree makes the compression efficient as well as encourages experiments with longer window sizes.
 LZ77 output tokens consist of a phrase offset, a match length and a character that followed the phrase. LZSS instead allows pointers and characters to be freely inter-mixed.
 Under LZ77, the encoder output a dummy match position with a length of zero for every symbol. LZSS instead uses a single bit as a prefix to every output to indicate whether it is an offset/length pair or a single symbol for the output.</p><p>
There were also some drawbacks noticed in LZSS algorithm:-<br>
 LZSS compresses poorly when it starts since it does not have any data in the text window for matches.
 LZSS faces trouble with preloading, where it has no idea what type of data will come in the input stream.
 The compression speed of LZSS may suffer as the window grows due to the extra work required to navigate and maintain a larger binary tree.
 The compression of smaller files in LZSS will suffer due to increased time required to build a full dictionary.
 Finally, the LZSS faces inefficiency in handling the duplicate strings. It’s possible to free up the space used by these duplicate strings in the text window allowing for expansion of the dictionary. However, the side effect is the decompression program has to keep track of the duplicate strings, which will result in significant cutback in expansion speed.</p>
<b>3. LZ78:-</b><p>
Instead of fixed length phrases from a window into the text, it just builds up phrases into one symbol at a time by adding a new symbol to an existing phrase when a match occurs.</p>
There were two drawbacks analyzed in LZ78 algorithm:<p>
 While parsing the input string, the related information crossing the phrase boundaries is lost. In many situations, there would be significant number of patterns crossing phrase boundaries and these patterns would probably affect the next symbol in that sequence.</p>
[Do hints in tabulated format]<br>
<b>1. LZ77</b><br>
--- Fixed Length phrases –> Lookahead Buffer and Search Buffer
--- Limitations – Fails in string replacement.<br><br>
<b>2. LZSS</b><br>
--- LZSS – String replacement.<br>
--- Limitations – No strings matching and Fails in Preloading.<br><br>
<b>3. LZ78</b><br>
--- Both String matching and String replacement.<br>
--- Limitations – Parsing issues and Optimal predictability is low.<br><br>
<b>4. LZMA</b><br>
--- Parsing and Encoding of source data, finite state compression using markov chain.<br>
--- Limitations – Limited speed in compression & attains low compression than Gzip which follows DEFLATE algorithm.