NumberPerceptron detects the Card value from a 26x36 pixel image.
* readNumberWeights(std::string str) reads the weights from the file str
* setW(NumberWeights weight) sets the weights of the Perceptron
* setImage(Image& im); adds the image which is converted to a BinaryImage
* Example: `NumberPerceptron p;` `p.setW(p.readNumberWeights("../../Numberweights"));` `p.setImage(im);`
* evalMax() returns the Value that is most probable.
* eval() returns a vector with the probablilities for each value. 

order of Values: <br/>
{"2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K", "A"}<br/>
{ 0 ,  1 ,  2 ,  3 ,  4 ,  5 ,  6 ,  7 ,  8  ,  9 ,  10,  11,  12}
