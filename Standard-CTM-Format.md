The standard CTM format is what is used when extending the [Default Implementations](#TODO). It allows all 47 potential CTM combinations to be done via only two textures.

# Texture Format

Standard procedures for creating CTM files is rather simple once understood. All is needed are two files, one of which the contains 4 "sub"-textures.

<p align="center">
  <img src="https://dl.dropboxusercontent.com/s/22jze3ftjo7567t/ExampleCTMLib.jpg"/>
</p>

The first file is a single standard texture, the texture of the block when it has no connections. The second file contains four textures of varying connection types.

Examples:

## ExhaustPlating.png

![ExhaustPlating.png](https://dl.dropboxusercontent.com/s/9rcq7f7j53kiuep/ExampleExhaustPlating.jpg)

## ExhaustPlating-ctm.png

![ExhaustPlating-ctm.png](https://dl.dropboxusercontent.com/s/ctpyivcmxr7miuc/ExampleExhaustPlating-ctm.jpg)

## In-Depth on these Four Textures inside the Second File

The top right texture is for vertical connections. Basically, what the texture will look like with only blocks on top and on bottom. 

![ExampleCTMV.jpg](https://dl.dropboxusercontent.com/s/t82idpltbxrrrj0/ExampleCTMV.jpg)

The bottom left texture is for horizontal connections. It's what the texture will look like with blocks on its left and right. 

![ExampleCTMH.png](https://dl.dropboxusercontent.com/s/ge0dn26hv9neqj7/ExampleCTMH.png)

The bottom right texture is for connections on top, right, bottom, and left. It's what the texture will look like on the center block when your arrange the blocks in a + formation. 

![ExampleCTMC.jpg](https://dl.dropboxusercontent.com/s/8y9nfpze7wq0sri/ExampleCTMC.jpg)

The top left texture is for connections on all 8 spaces. It's what the texture looks in the center of a 3x3 block formation.

![ExampleCTMA.jpg](https://dl.dropboxusercontent.com/s/b73exaysg3wfun2/ExampleCTMA.jpg)

Using these 2 (or technically 5) textures, CTMLib can assemble any possible combination of connections.