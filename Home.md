Welcome to the Organization wiki! Here we can organize information on the atlas-calo-ml project.

Meeting notes:
* October 5 meeting: https://indico.cern.ch/event/962685/
  * Intro:
    * Job ad for TRIUMF posted: send those you think would be interested to apply!
    * Ben: should we do a hackathon to get started on Pflow? *yes*
      * Order one-month or so from now?
  * Albert: learning pion resolutions
    * Can use modified "genearlized absolute loss function" to learn quantiles: 86% and 14% allow for the 68% IQR to be measured
    * The learned quantiles do seem to perform as expected!
    * There's an unusual subset of events, that 'cross' quantiles
      * But a low enough fraction that this isn't too much of a problem?
    * David: what does it mean to learn a resolution per particle?
      * Albert: we're essentially learning an 'uncertainty' per particle
      * Ben: The average is also an 'average quanitty' over the training set
      * Discussion on what it means to understand the resolution per particle
    * Piyush: Do you train separate networks each time?
      * Yes
    * Piyush: What if you just calculate the IQR by hand? 
        * Get a resolution per particle, using the full cluster information: could do this 'by hand' but only in smpler cases
    * Aaron: What does this actually tell us?
      * Given a particular image, what is the *resolution* (not error) on that
      * It's not an uncertainty: it's a resolution
    * David; the jet resolution depends on the ensemble you used to measure it
      * Same thing here: but we have a  very precise statement, because we're using the image as input
    * David: s5: why aysmmetric?
      * Albert: going back to s3: these inputs do look to be aysmmetric on s3, so the network itself is learning something funny
    * Wojtek: take denominator to be the 'directional' element of the IQR (depending on the over or undershoot)
    * Wojtek: can we have one network to train all three?
      * Ben: we can make 'q' random (uniformly sampled), then you can learn all the quantiles at once, but this is very tricky to do in practice
    * Max: what will we use this for?
      * Pflow: decide what to subtract
      * Wojtek: build a likelihood for a full jet
  * Piyush: 
    * Learning about out of cluster and dead material
    * Using decision trees
    * Can do a pretty good job of predicting the out of cluster energy!
    * Some weird peak structures though?
    * Dead material predictions are way better
    * Also tests of using 'cheating' variables vs just more reasonable inputs
    * Feature importance also studied
    * Isolation variable not in the ntuples right now: should be added ACTION
    * Will also add pre-sampler
    * David: first features all seem to be energies? That's surprising that they're all so important, naively should be redundant?
      * Some decision trees had restricted variables?
      * Cluster eng tot used: just as a proxy for our outputs from NNs
    * Aaron: train in a variety of topologies?
      * Makes sense! Out of cluster is kind of trivial in this context
    * Max: comparison to LC OOC and DM calculations?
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