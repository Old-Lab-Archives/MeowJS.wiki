<br>The proposed architecture is composed of the following components:-<p>
--- Original Source = Input data<br>
--- Vector Quantization/Inverse Vector Quantization = Dependent of Bitmasking and hidden markov. It works with <a href="http://geekresearchlab.net/mtechproject/index.php?controller=post&action=view&id_post=74">Forward/Inverse DCT</a> computations.<br>
--- Bitmasking = An independent component that provides support to speed-up vector quantization.<br>
--- Hidden Markov = An independent component that provides prediction power to vector quantization.<br>
--- HTTP = The intermediate between Encoder level and Decoder level, that provides the transfer power of data transmission flow.<br>
--- Final original source = The data successfully reaches destination after successful reconstruction.
</p>
<br>
![Proposed Architecture](http://geekresearchlab.net/experiments/Picture1.jpg)
