# **Defining Primer Binding**


------------------

***Under Development / To Do***


* Add in what the optimal binding dictionary output looks like and why this is necessary.

* Add in the fact that surrounding region is taken into consideration to enable accurate score calculation when sliding across the window

------------------

**Aim** = *The aim of this section is to highlight how Primed Inclusivity determines the specific primer binding site in the presence of genetic variants.*

------------------

The presence of SNPs within a primer binding site will result in a single mismatch arising within the given primer-template complex, however typically the primer binding region remains the same.


```

# Complete complementary binding to

Primer                 5'-CACATCTAGGTTTCGTCCGGGTGTGACCGA
                          ||||||||||||||||||||||||||||||
Reference Sequence     3'-GTGTAGATCCAAAGCAGGCCCACACTGGCT



# Presence of SNP in primer binding site.

Primer                 5'-CACATCTAGGTTTCGTCCGGGTGTGACCGA
                          |||||||||||||||||||||||||||-||
Variant Sequence 1     3'-GTGTAGATCCAAAGCAGGCCCACACTGACT


```


However, the presence of an insert or deletion (INDEL) may result in a frame-shift regarding the primer binding site with several alternative options available, as shown below.

```

# Presence of Insertion


# Option 1

Primer                   5'-CACATCTAGGTTTCGTCCGGGTGTGACCGA
                                      ||||||||||||||||||||
Variant Sequence 2     3'-GTGTAGATCCAAAAAGCAGGCCCACACTGGCT



# Option 2

Primer                 5'-CACATCTAGGTTTCGTCCGGGTGTGACCGA
                          |||||||||||||
Variant Sequence 2     3'-GTGTAGATCCAAAAAGCAGGCCCACACTGGCT



```

The current design of Primed Inclusivity only allows one primer binding option to be carried forward and as such the FindOptimalBinding() function in the core.py module of PrimedInclusivity facilitates this.


First all possible primer-template combinations are created by first aligining the 5' and 3' terminus of primer and template respective with a single nucleotide overlap and subsequently shifting the alignment through 1 position at a time until the 3'-terminus of the primer is overlapping with the 5' end of the template.

```
###########
# Start   #
###########

Primer                 5'-CACATCTAGGTTTCGTCCGGGTGTGACCGA
                                                       -
Variant Sequence 2                                  3'-GTGTAGATCCAAAAAGCAGGCCCACACTGGCT

###########
# Shift 1 #
###########


Primer                 5'-CACATCTAGGTTTCGTCCGGGTGTGACCGA
                                                      -|
Variant Sequence 2                                 3'-GTGTAGATCCAAAAAGCAGGCCCACACTGGCT

###########
# Shift 2 #
###########

Primer                 5'-CACATCTAGGTTTCGTCCGGGTGTGACCGA
                                                     |--
Variant Sequence 2                                3'-GTGTAGATCCAAAAAGCAGGCCCACACTGGCT


###########
# Shift 3 #
###########

Primer                 5'-CACATCTAGGTTTCGTCCGGGTGTGACCGA
                                                    |--|   
Variant Sequence 2                               3'-GTGTAGATCCAAAAAGCAGGCCCACACTGGCT


```

For each primer-template complex formed by shifting the two sequences, a score is calculated which is subsequently used to determine the optimal primer-template  complex.

During this calculation user defined scalars are added (below) which can be changed when running the program via the CLI.


| **Variable ID**                  | Symbol |  **Default Value** |
|--------------------------------  |----- | -----------------  |
| ComplementaryScalar              | A | 1 |
| MismatchScaler                   | B | 1 |
| AdjacentMismatchScalar           | C | 1.5 |
| AnchorRegionMismatchScaler       | D| 1.2 |
| AnchorAdjacentMismatchScalar     | E | 2 |

In addition, the size of the primer 3' anchor region is defined, from which extension occurs.

| **Variable ID**                   |  **Default Value** |
|--------------------------------   | -----------------  |
| AnchorRegion                      | 5 |


For each complex, we iterative over each nucleotide of the primer in the 5' to 3' position.

* If the nucleotide is complementary to the template (C).

* If the nucleotide is mismatched to the template, outside the anchor region (M1).


* If the nucleotide is mismatched to the template, outside the anchor region but the adjacent in the 5' direction to another mismatch (M2).


* If the nucleotide is mismatched to the template, inside the anchor region (M3).

* If the nucleotide is mismatched to the template, outside the anchor region but the adjacent in the 5' direction to another mismatch (M4).

```
Score = (A x C) - (B x M1) - (C x M2) - (D x M3) - (E x M4)
```

The primer-template complex with the highest score is subsequently carried forward.
