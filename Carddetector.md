Carddetector is a  class that takes a Card during initialization and isolates the Number of the playing card. 
* currentCard holds the file name and is used for Debugging.
* isolateCard() -- isolates the playing card by detecting the background and rotating, scaling and translating the card.
* isolateValue() -- crops the image down to only the card number, must be used **after** isolateCard()
* retrieveValue(Image& im) --returns the image in "value"
