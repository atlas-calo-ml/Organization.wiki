Welcome to the Organization wiki! Here we can organize information on the atlas-calo-ml project.

Meeting notes:
* August 31 meeting https://indico.cern.ch/event/950537/ 
  * Nicholas working on Calo + track datasets
  * Aaron working on close-by pion samples
  * Albert working on learning resolution
  * Sylvia working on updating 'no classification results': include also pi- now
    * Seems quite dependent on composition! Perhaps not surprising 
    * Ben: maybe MAE is better? (Probably not)
    * Ben: Perhaps not a problem, would have to be careful to get 'physical' composition, but could also try something like numerical inversion
    * Ben: Could try simultaneous regression + classification with combined loss function?
      * Piyush: Could also have just two outputs, two different loss's, should work this way too
* August 14 meeting
  * Presentation from Sylvia on 'classification skip' regression
    * Regression with EM Prob + energy already is able to do very well
    * Regression with all images + eta + energy does super well without any classification
      * Should test with different compositions: can just add the pi- samples to double charged pions
      * Adding an auxiliary target (classification output?) might help training, might also be useful
    * Piyush: questions on models ('simple flat DNN' for the images, and simple 3 layer DNNs for feature-based)
  * Nicholas: working on tracking integration
  * Software plans: Danush joining, welcome!
    * ONNX might be something Danush could contribute to
    * The rest of us might have to do the Calo stuff...
    * Where does the code go? Calo or FlowElement?
      * Scales may have been removed for run3 because they are not thread safe...
      * Shallow copy may be the right solution for LC, could be what we do as well
      * Could be done in FlowElement as well: https://gitlab.cern.ch/atlas-particleflow-software/athena/-/blob/mhodgkin_newPFlowEDM/Reconstruction/eflowRec/src/PFLCNeutralFlowElementCreatorAlgorithm.cxx as example
* [May 15](https://docs.google.com/document/d/1gOBe3U8whyTY0wHbZMhxmyDZLMqUZ8jM6tO-AqbmR5Y/edit)
* [May 8](https://docs.google.com/document/d/1__9DOsRiYrJPh0Wr-1hhdXZWJQt0w1NRuKRN7KyRTdA/edit#heading=h.q3zug3i2lvjq)
* [May 1](https://docs.google.com/document/d/1vq6vhouL7VT3eEEz7QsncqtbFrjDBI4VIaMmp1VcVTo/edit)