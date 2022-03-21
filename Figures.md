### Covariate Shift:

Plot showing the covariate shift for labels in provided train and validation data:

<img width="406" alt="image" src="https://user-images.githubusercontent.com/36505689/159244604-e238de65-4a46-445e-a145-50528165d595.png">

The distribution in GEX (labels) values across all chromosomes is not drastically different, given a randomly balanced training subset vs full validation set. The data extends in the negative range which is something to keep in mind. Also remember that the data is a ZINB distribution - may cause issues with the Gaussian input assumption of deep-neural nets. - Dean