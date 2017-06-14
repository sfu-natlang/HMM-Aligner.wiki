# Introduction

`FileIO` is located in `src/fileIO.py`. It contains functions used to handle file operations in the Aligner.

The description here is of module version 0.2a.

# Dependency

### Supported Data Format

* [v0.1a](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Alignment-Data-Format-V0.1a)

* [v0.2a](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Alignment-Data-Format-V0.2a)

# Changes from v0.1a

Comparing to v0.1a, in v0.2a the export function can now export alignment with alignment types. Also, it adds support to Alignment Data Format v0.2a.

# Functions

### def exportToFile(result, fileName)

Parameters:

* `result`: `Alignment`, [detailed description of this format](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Alignment-Data-Format-V0.2a#alignment)
* `fileName`: `str`, the file to export to

### def loadBitext(file1, file2, linesToLoad=sys.maxint)

Parameters:

* `file1`: `str`, the first file to read
* `file2`: `str`, the second file to read
* `linesToLoad`: `int`, the lines to read

Return:

* `Bitext`, [detail of this format](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Dataset-Data-Format-V0.1a#bitext).

### def loadTritext(file1, file2, file3, linesToLoad=sys.maxint):

Parameters:

* `file1`: `str`, the first file to read
* `file2`: `str`, the second file to read
* `file3`: `str`, the third file to read
* `linesToLoad`: `int`, the lines to read

Return:

* `Tritext`, [detail of this format](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Dataset-Data-Format-V0.1a#tritext).

### def loadAlignment(fileName, linesToLoad=sys.maxint):

Parameters:

* `fileName`: `str`, the Alignment file to read
* `linesToLoad`: `int`, the lines to read

Return:

* `GoldAlignment`, [detail of this format](https://github.com/sfu-natlang/HMM-Aligner/wiki/API-reference:-Alignment-Data-Format-V0.2a#goldalignment).

# File formats

## Source/target language text files

UTF-8 text files. Each line contains one sentence, sentences are segmented in which words are separated by `space`. One language each file.

## Gold Alignment files(.wa)

UTF-8 text files. Each line contains one sentence. Alignments of words of in one sentence are separated by `space`. Each alignment is represented in the following format:

1. `"NN-MM"`, where `NN` and `MM` are integers, means that there is a certain alignment between the `NN`th word of the source sentence and the `MM`th word of the target sentence. In addition, `MM` could be of the format: `"M1,M2,M3,..."` which means that there are certain alignments between the `NN`th word of the source sentence and each of the `Mi`th words of the target sentence.

2. `"NN?MM"`, where `NN` and `MM` are integers, means that there is a probable alignment between the `NN`th word of the source sentence and the `MM`th word of the target sentence. In addition, `MM` could be of the format: `"M1,M2,M3,..."` which means that there are probable alignments between the `NN`th word of the source sentence and each of the `Mi`th words of the target sentence.

3. `"NN-MM-TT"`, where `NN` and `MM` are integers, `TT` is a `str` representing the type of the alignment. It means that there is a certain alignment between the `NN`th word of the source sentence and the `MM`th word of the target sentence, both of which are of `TT` type.

