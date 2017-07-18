Welcome to the HMM-Aligner wiki!

* [API reference](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-Reference)

* [Experiments on Chinese-English](https://github.com/sfu-natlang/HMM-Aligner/wiki/Current-Experiments-on-Chinese-English-dataset)

* [Experiments on German-English](https://github.com/sfu-natlang/HMM-Aligner/wiki/Experiments-on-German-English)

* [Experiments on French-English](https://github.com/sfu-natlang/HMM-Aligner/wiki/Experiments-on-French-English)

Currently the master branch uses Numpy to speed up the training. They are however unfortunately a bit harder to read of course, so the old versions are kept in `src/models/old`. If you copy these models out they will be able to run as they are using the same API as the Numpy versions, there are minor differences in the decoding part but the training code are essentially the same, if you want to understand how our aligner works they should be very useful.