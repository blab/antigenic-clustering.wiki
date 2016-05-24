## Clustering thresholds

* Default MDS precision for H3 should be 0.1.
* Default MDS precision for H1 should be 0.3.

## Adjacency matrix legend

Each virus is assigned to its closest vaccine strain. Each cell in the adjacency matrix represents two distinct viruses. The cell is darkened by the degree to which these two viruses fall into the same cluster. If both viruses belong to the same antigenic cluster, then this cell is colored according to the vaccine strain assigned. If viruses belong to different antigenic clusters, then this cell is colored gray.

## Jump plot

Replaces current Figure 3 (streamplot of jump distributions). Show each antigenic jump as point with x being transition (1 to 11) and y being jump size. Show mean jump size as point and 95% HPD as line.

