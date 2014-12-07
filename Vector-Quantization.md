<br>
<p>Image quantization is termed as the process of mapping the continuous set of pixels. The encoder mapping performed in the image quantization is termed as the image quantization process. The decoder mapping performed in the image quantization is termed as the inverse image quantization.</p>
<p>
There are two kinds of image quantization namely “scalar quantization” and “vector quantization”.
<p>
In scalar quantization, each sample or pixel is quantized independently. A scalar quantizer maps a continuous probability density function into a discrete set of reconstruction levels through the set of decision levels mapping the continuous set of pixels.
</p><p>
In vector quantization, each pixel is not quantized, but instead, a set of continuous pixels are represented as vector through the vector states.</p>
</p>
<br>
<b>How it works?</b>
<p>As the vector quantization is the set of continuous pixels represented as set of vectors through vector states, where the set of vectors are termed as "codebook" in both encoder as well in decoder level. Each vector in the codebook will be assigned a binary index.</p>
<b>(a) Encoder level:</b><br>Step 1--- Compressing into code blocks.<br>Step 2--- Generation of codebook for the code blocks.<br>Step 3--- Eliminating data redundancy.<br>Step 4--- Optimized codebook generated.<br>Step 5--- Transformed into code vectors from indices.
<br><br>
<b>(b) Decoder level</b><br>Step 1--- Reverse process is applied.<br>Step 2--- Reconstruction of data into original format.<br><br>
![](http://geekresearchlab.net/experiments/Picture2.jpg)
<p>
The vector quantization can be classified into:-<br>
(i) Memoryless Vector Quantization<br>
And<br>
(ii) Vector Quantization with Memory</p>
<p>
Starting with Memoryless Vector Quantization:- The quantization is being performed independently with the help of the most preferred algorithm "K-means clustering algorithm".
But there is something better than this Memoryless vector quantization.
The hidden markov comes into the game where it does provide in giving finite set of possibilities, in which the possibilities can be extended from one state to any state. This also means that it doesn't totally rely on the previous one followed in memoryless vector quantization (one-to-one transition).
In web performance, it means:- The data that needs to be transmitted or loaded and when there is one byte is about to get a loss, the next byte should go ahead. (i.e.) Bytes are not dependent over eachother during the independent transfer.</p>