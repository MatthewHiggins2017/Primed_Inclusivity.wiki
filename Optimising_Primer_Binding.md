# **Defining Primer Binding**


------------------

***Under Development***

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
