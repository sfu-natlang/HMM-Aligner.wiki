# Introduction

The data structure used to store alignments are not specifically defined as a class, but rather as is.

Data of these formats will be seen passed to functions, methods of the Aligner.

The description here is of module version 0.2a.

# Dependency

### Backward support:

* [v0.1a](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Alignment-Data-Format-V0.1a)

Modules that require data format v0.1a can use v0.2a data.

# Changes from v0.1a

New data format adds support to alignment types.

# Alignment data format for entire sentence

## SentenceAlignment

`SentenceAlignment` is the only data format used in the Aligner to store the alignment of one sentence.

It is basically a list, with each element being a tuple of 2 integers(or optionally, 2 integers and a str). The following are examples:

    sentenceAlignment1 = [ (f_1, e_1),
                           (f_2, e_2),
                             ... ...
                           (f_n, e_n) ]

    sentenceAlignment2 = [ (f_1, e_1, type_1),
                           (f_2, e_2, type_2),
                             ... ...
                           (f_n, e_n, type_3) ]

Each tuple above represents a pair of aligned words from the source sentence and target sentence, marked by their original positions in the sentence. Additionally, the third element in each tuple represents the alignment type.

For example, for the following alignment:

![](https://github.com/sfu-natlang/HMM-Aligner/blob/master/support/graph_data_1.png)

The `sentenceAlignment` with no type would be (order doesn't matter):

    sentenceAlignment = [ (1, 4),
                          (2, 3),
                          (3, 1),
                          (4, 2) ]

Please note that in this data format, to match the data format of gold alignments the index of the first word should be 1 instead of 0.

In the event that there are multiple words aligned to the same source word, for example:

![](https://github.com/sfu-natlang/HMM-Aligner/blob/master/support/graph_data_2.png)

There would be two entries for the source word "gefällt", which is a verb meaning "attracts/makes one like":

    sentenceAlignment = [ (1, 5),
                          (2, 2),
                          (2, 4),
                          (3, 1),
                          (4, 3) ]

# Alignment data formats for entire dataset

## Alignment

`Alignment` is the data format used to store the alignments produced by the Aligner. It is the most common alignment data format of the Aligner.

An `alignment` is in fact an ordered list, with each element of `SentenceAlignment` format. The following is an example:

    alignment = [ sentenceAlignment1,
                  sentenceAlignment2,
                       ... ...      ,
                  sentenceAlignmentN ]

Unlike `SentenceAlignment`, the order of the list here naturally matters.

## GoldAlignment

`GoldAlignment` is the data format used to store the reference alignments. It is different from `Alignment` for the following reasons:

1. Our current Aligner doesn't produce certain alignments and probable alignments separably, in contrast to gold alignment, which usually contains certain alignments and probable alignments.

2. a `goldAlignment` is not a tuple of two `alignment` because it would not be inconvenient this way, and it would be a bit easier to compare a `goldAlignment` and an `alignment`, like in `Evaluators`.

A `goldAlignment` is a list of dicts:

    goldAlignment = [ goldAlignmentEntry1,
                      goldAlignmentEntry2,
                           ... ...      ,
                      goldAlignmentEntryN ]

each dict being the following format:

    goldAlignmentEntry = { "certain": sentenceAlignment1,
                           "probable": sentenceAlignment2 }

in which `sentenceAlignment1 ` and `sentenceAlignment2` are `SentenceAlignment` of format.