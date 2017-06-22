# Introduction

This is the API reference to the Aligner main programme (`src/aligner.py`).

The description here is of main version 0.3a.

# Changes (Comparing to 0.2a)

* added config files to main programme. Everything else is the same.

# Options

Run

    > python aligner.py -h

To see all options.

# Config file

A sample config file is provided in `src\sample_config_file.ini`.

The purpose of a config file is to provide information regarding specific testing and training data, instead of having to type all the options on the console.

The config file is divided into 3 sections: General, TrainData, and TestData.

    [General]
    DataDirectory = ~/Data/
    TargetLanguageSuffix = cn
    SourceLanguageSuffix = en

    [TrainData]
    TextFilePrefix = train
    TagFilePrefix = train.tags
    AlignmentFileSuffix = wa

    [TestData]
    TextFilePrefix = test
    TagFilePrefix = test.tags
    Reference = FULLPATHTOFILE.WA

The aligner will search for files that matches the prefix and suffix given above in the `DataDirectory`. Please note that currently `Reference` has to be the full path.

# Dataset formats

The descriptions of file formats supported by this version are [here](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-FileIO-V0.2a#file-formats).

# Individual modules

* [Alignment Data Format (V0.2a)](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Alignment-Data-Format-V0.2a)

* [Dataset Data Format (V0.1a)](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Dataset-Data-Format-V0.1a)

* [FileIO, File Format (V0.2a)](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-FileIO-V0.2a)

* [API for Alignment Models (V0.2a)](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Models-V0.2a)