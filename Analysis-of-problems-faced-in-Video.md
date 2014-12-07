<b>Overview of Video coding:<p>
Understanding the mechanism followed in video coding:--</b></p>
<b>(a) Video Encoding</b>
<br>
Step 1: Block matching
<br>
Step 2: Loop filter
<br>
Step 3: Prediction mode
<br>
Step 4: Prediction error
<br>
Step 5: DCT
<br>
Step 6: Quantization
<br><br>
<b>(b) Video Decoding</b>
<br>
Step 7: Inverse quantization
<br>
Step 8: VL encoding
<br>
Step 9: Multiplexing
<br>
Step 10: Channel encoding
<br>
Step 11: Inverse DCT
<br>
Step 12: Reconstruction
<br><br>
<b>Analyzing the issues faced during video coding:</b>
<p>
The video coding mechanism is built using H.26x and MPEGx algorithms.<br>
It undergoes spatial redundancy, which can be solved through DCT coding. It also undergoes Temporal redundancy that can be solved through DPCM coding. Then, it undergoes statistical redundancy that could be solved through entropy coding.
</p>
<p>
The major issue faced in video coding is "scalability of frames", which leads to video buffering and streaming bits gets into collision.
</p>