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
