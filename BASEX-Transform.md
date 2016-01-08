The BASEX transform uses a basis set of gaussian-like functions that have a well-known analytic Abel transform. Thus, the transform can be completed using simple linear algebra. While the basis set generation process can take several second or minutes for larger images (larger than ~1000x1000 pixels), the basis sets can be stored on disk and loaded quickly once generated. The transform can then proceeded much more quickly. 

http://scitation.aip.org/content/aip/journal/rsi/73/7/10.1063/1.1482156

http://www-bcf.usc.edu/~reisler/assets/pdf/67.pdf

Good information about interpreting the equations in the paper and implementing the up/down asymmetric transform:
https://github.com/PyAbel/PyAbel/pull/54#issuecomment-164898116