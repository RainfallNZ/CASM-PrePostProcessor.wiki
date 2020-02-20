## Background
CASM - Contaminant Allocation and Simulation Model enables estimation of contaminant loads and concentrations in waterways. It is a product of Streamlined Environmental, developed by Dr Tim Cox. Details are available from the [Stream lined modelling web page](https://streamlined.co.nz/our-services/modelling/).
CASM requires details of the stream network being simulated, the point source loads, the diffuse loads, and the locations of measurement sites with flow rates and measured loads.
To simplify preparation of that data, R scripts have been developed that access various data sources and reformats it in a manner that is aligned to the CASM requirements.
## CASM pre-processor
There are five primary input requirements:
1. Stream network
1. Point sources of contaminants
1. Diffuse sources of contaminants
1. Measurement Sites
1. Output reporting locations

### Stream network
The stream network is created from REC V2.
All points that need to be on the network are identified, together with their nearest REC V2 reach number (nzsegment attribute). Currently associating the reach with a point is a manual job, as the locational uncertainty of the reaches can lead to incorrect associations if it is done automatically.
The script has a function which crawls down the REC network from every point. All these downstream networks are combined (with duplicates discarded) to provide the minimal CASM network.  
Another function then allocates a label for each tributary of the network. This is done by crawling up the network from each outlet. The outlet tributary is labelled 1. When a junction is met the downstream label is applied to the largest tributary (based on length to the headwater REC attribute). Branch tributaries are given new labels and the process continues.  
A function calculates the location of stream junctions (and points). Locations are provided as the distance downstream of the connected tributary to its origin. Note, this is different to the actual CASM requirement which uses a distance upstream to some arbitrary point. 
## CASM post processor
The post-processor is intended to provide tables and graphs of the CASM simulation output.
