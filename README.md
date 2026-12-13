# Lossless Text and Grayscale Image Compression

A MATLAB/Octave-oriented coursework project exploring reversible compression for text and monochromatic images. The source includes entropy coding and transform/prediction techniques, with sample text and bitmap inputs.

![Reversible compression and decoding pipeline](codec-pipeline.svg)

## Topics represented in the source

- Run-length and delta encoding
- Burrows–Wheeler and move-to-front transforms
- Huffman and LZW coding helpers
- Image prediction and block-based compression
- Text and image encode/decode scripts

## Run

Open the MATLAB scripts from the project directory and run the relevant demo or entry script (for example, `algoritmos_finais_demo.m` or `mainPL2.m`). Some scripts use the included sample files and expect relative paths to remain unchanged.

## Scope

This is an educational collection of experiments and scripts, not a maintained general-purpose codec package. Confirm that an encoder/decoder pair matches before relying on a particular workflow.