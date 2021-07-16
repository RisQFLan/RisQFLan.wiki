This page provides additional material for the following paper, recently published at [Computers & Security](https://www.sciencedirect.com/science/article/pii/S0167404821002054):
* [Quantitative Security Risk Modeling and Analysis with RisQFLan](https://github.com/RisQFLan/RisQFLan/blob/master/supplementaryMaterial/COSE/cose.pdf)

For reproducibility, we provide a RisQFLan project containing all models and experiments described in the draft.
* Download the archive from [here](https://github.com/RisQFLan/RisQFLan/blob/master/supplementaryMaterial/COSE/modelsDraft.zip) 
* Decompress the archive
* Import the project in RisQFLan: 
  * Open RisQFlan. From the top menu bar click on _File_, and select _Import_
  * Choose _General_, select _Existing Projects into Workspace_ and click _Next
  * Click _Browse..._ and locate the folder obtained decompressing the archive. Tick _Copy projects into workspace_ and then hit _Finish_
* Analyze a model
  * Open the RisQFLan model of interest from RisQFlan's project explorer, and click the button ![https://github.com/RisQFLan/RisQFLan/blob/master/m.jpg](https://github.com/RisQFLan/RisQFLan/blob/master/m.jpg) to run the analysis specified in it.
  * This includes
    - Statistical Model Checking with [MultiVeStA](https://github.com/andrea-vandin/MultiVeStA/wiki) 
    - Probabilistic Model Checking by exporting the explicit underlying state-space (DTMC) for [PRISM](https://www.prismmodelchecker.org/) or [STORM](https://www.stormchecker.org/)