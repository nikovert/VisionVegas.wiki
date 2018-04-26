```cpp
void singleCard(){
    Card card;
    Image im;
    card.loadBackgroundPerceptron();
    std::string errmsg;
    
    std::string numbers[] = {"2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K", "A"};
    
    std::string str = "../../";
    std::string file = "captured.pnm";
    std::cout << "Reading File: " << file << std::endl;
    
    str.append(file);
    //read the image
    card.readImage(errmsg, str);
    //create a carddetector with the current card
    Carddetector detector(card);
    
    //isolate the card by detecting the background and rotate
    if(detector.isolateCard()){
        detector.isolateValue();    //now cut the card so that only the number of the card is shown
        detector.retrieveValue(im); //return the croped number
        NumberPerceptron p;         //load the Perceptron for the value detection
        p.setW(p.readNumberWeights("../../Numberweights")); //have the perceptron red its weights
        p.setImage(im);             //add the image to the Perceptron
        int result = p.evalMax();   //evaluate the value
        
        // output value of the card
        std::cout << "Card value: " << numbers[result] << "\n";
        
        // write image to disk
        std::string output = "output_" + file;
        if(!im.writePNM(output,errmsg)) return;
    }
    else
        std::cout << "Card Failed!" << "\n";
}
```