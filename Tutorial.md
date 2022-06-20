# **PrimedInclusivity Tutorial**

-----------------------

**Summary**

The following tutorial will walk through the assessment of an RPA primer set and the creation of custom modules. A copy of all files created during this tutorial can be found at **Tutorial Files**. This tutorial has specifically been designed to simply the analysis, to demonstrate clearly the logic behind each step.

**Note** - *This page is under development.*


-----------------------

# **Analysis Preparation**


First we shall create a new directory and download the relevant target sequence (VirusA) and associated multi-sample VCF representing known population diversity.

```
mkdir PI_Tutorial
cd ./PI_Tutorial

wget https://github.com/MatthewHiggins2017/Primed_Inclusivity/blob/master/Tutorial/VirusA.fasta
wget https://github.com/MatthewHiggins2017/Primed_Inclusivity/blob/master/Tutorial/Target.vcf.gz
wget https://github.com/MatthewHiggins2017/Primed_Inclusivity/blob/master/Tutorial/Target.vcf.gz.tbi

```

To define the primer set of interest please create the following files:


**Primers.csv**

```
nano Primers.csv
```


```
PrimerID,PrimerSeq,BindingChromo,BindingSite,Sense
FP_1,CTCAGTTTGCCTGTTTTACAGGTTCGCGAC,VirusA,310,+
RP_1,GATCGGCGCCGTAACTATGGCCACCAGCTC,VirusA,653,-
```

The primers file is a CSV made up of 5 columns. The PrimedID, which should be unique for each primer. The primer sequence in the 5'-3' direction. The chromosome which the primer binds to following nomenclautre in target fasta file (Virus A). The binding of the first nucleotide in each primer, assuming target fasta is (+) sense, as such this will correspond typically to the 5' end of the forward primer and the 3' end of the reverse primer. Finally, the primers sense relative to the target fasta sequence provided (Virus A).    


**Sets.csv**

```
nano Sets.csv
```


```
SetID,Primers_Included
Tutorial_Set_1,FP_1:RP_1
```

The sets CSV file is made up of two columns. The first specifies the set specific ID which should be unique for each entry. The second column informs PrimedInclusivity what primers are associated with each set, using the unique PrimedIDs seperated by a colon.



**VCF**

Now the relavent primer set and target of interest have been defined we can take a closer look at the multi-sample VCF to be utilised, which captures the genetic variation in VirusA.

```
##fileformat=VCFv4.1
##FILTER=<ID=PASS,Description="All filters passed">
##contig=<ID=VirusA,length=1750>
##INFO=<ID=QNAME,Number=1,Type=String,Description="Query name">
##INFO=<ID=QSTART,Number=1,Type=Integer,Description="Query start">
##INFO=<ID=QSTRAND,Number=1,Type=String,Description="Query strand">
##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	Sample_1	Sample_2	Sample_3	Sample_4	Sample_5	Sample_6	Sample_7	Sample_8	Sample_9	Sample_10	Sample_11	Sample_12
VirusA	323	.	GTTTT	GT	60	.	QSTART=70;QSTRAND=+	GT	1/1	./.	1/1	./.	./.	1/1	./.	./.	./.	./.	./.	./.
VirusA	662	.	GGC	GGGC	60	.	QSTART=70;QSTRAND=+	GT	./.	./.	./.	./.	1/1	1/1	./.	./.	./.	./.	./.	./.

```

From the VCF file we can see that across the 12 samples included, two variant sites. An 3bp deletion which overlaps with the forward primer binding site and a 1bp deletion which overlaps with the reverese primer binding site. As such for both the forward and reverse primers we would expect two binding site variants to exist within in the population. In total we observed that 4 out of the 12 samples, will contain binding site variants and as such the complementary binding ratio should equal 0.66.


**Representation Guide JSON**

Lets assume that Virus A has only been found in England and Wales and the reported incidence is that for every 1 person infected in Wales, 4 are infected in England (20:80 split). However, the 12 samples defined in our VCF have been evenly collected between England and Wales so respectively 6 for each country. As such we can account for the discrepancy in the known distribution of VirusA and the samples we have in our VCF file by creating a representation json file as outlined below.  


```
nano RepGuide.jsons
```


```
{"Representation":
  { "RepTags": {"Country": {"England":80,
                            "Wales":20}},
   "SampleTags": {"Sample_1": {"Country":"Wales"},
                 "Sample_2": {"Country": "Wales"},
                 "Sample_3": {"Country": "Wales"},
                 "Sample_4": {"Country":"Wales"},
                 "Sample_5": {"Country": "Wales"},
                 "Sample_6": {"Country": "Wales"},
                 "Sample_7": {"Country":"England"},
                 "Sample_8": {"Country": "England"},
                 "Sample_9": {"Country": "England"},
                 "Sample_10": {"Country":"England"},
                 "Sample_11": {"Country": "England"},
                 "Sample_12": {"Country": "England"}}}}

```

Now we have define the representation file, together with the VCF file we can make a manual deduction regarding the expected adjusted complementary binding ratio. All samples which contain binding site variants were identified in Wales (4 out of 6), making the wales specific complementary binding ratio 0.33. In comparison, no alternative binding sites were identified in samples from England and as such the country specific complementary binding ratio is 1.00. As such we would expect the adjusted population wide complementary binding ratio to be equal to (0.20 * 0.33) + (0.80 * 1.00) = 0.87 when accounting for the difference in incidence.

-----------------------------------------

# **Quick Run Analysis**

Now we have all our files prepared we can run our first analysis, using default conditions. In addition, due to the manual inspection earlier we can deduce.


To validate this we can run through our first PrimedInlcusivity analysis, following the commands below.


```

# First configure PrimedInclusivity to ensure it is running under default settings
python PIConfig -D


# Next create the output directory
mkdir Tutorial_Run_1_Output


# Finally run the PrimedInclusivity command, defining the files generated above.

python PrimedInclusivity -i Tutorial_Run_1 \
                        -v Target.vcf.gz \
                        -t VirusA.fasta \
                        -p Primers.csv \
                        -s Sets.csv \
                        -o Tutorial_Run_1_Output/ \
                        -RG RepGuide.json \
                        -OT A

```

On analysis completion we can inspect the output file generated. The unadjusted and adjusted values should match our earlier manual deductions of 0.66 and 0.8 respectively.

```
nano Tutorial_Run_1_Output/Tutorial_Run_1_Sets.csv
```

```

SetID,Primers_Included,Unadjusted_PB,Adjusted_PB
Tutorial_Set_1,FP_1:RP_1,0.66,0.86

```

It is worth familiarising yourself with the other files in the Tutorial_Run_1_Output directory to see a full breakdown of the analysis completed and the structure of intermediate files.

----------------------------------------------------------

# **Adding Custom Modules**


**Custom Module Addition**

Beyond simply classifying the presence or absence of complete complementarity, we could expand the assessment by including a minimum length threshold, regarding complementary binding for the primer-template complex assuming it is 3' anchored. This is typically ~18bp for RPA reaction as defined in literature. As such we can add custom classification and output modules to be used in the relative engines.




First we need to create a new python file to define the new classification module.


```
nano MinLenClassification.py

```

Subsequently copy and paste the code below into the new module. Note all custom custom classifications must start with CE_ and will take the same 2 input parameters of the Primer Seq and Optimal Binding Dictionary (See optimal binding dictionary).


```
#!/usr/bin/env python3


# Function to capture length of primer from the 3' terminus binding
# desired target site, terminating with 3 or more adjacent mismatches.


def CE_MinLenCapture(PrimerSeq, OptimialBindingDict):

	# Extract binding array, and strip possible leading mismatches from
	# 5' terminus. Then convert back into list and invert so now 3'-5'
	BindingArray = list(''.join([str(x) for x in OptimialBindingDict['MaxRelBindngSeq']]).lstrip('0'))[::-1]


	# Determine min-length from 3' terminus.
	MismatchCount = 0
	LastValidLength = 0
	for i in range(len(BindingArray)):
		if BindingArray[i] == '1':
			LastValidLength = i
			MismatchCount = 0

		else:
			MismatchCount +=1
			if MismatchCount == 3:
				break

	# Have to +1 as python zero indexed.
	MinLenEntry = 'MinLen:{}'.format(str(LastValidLength+1))


	return MinLenEntry

```

Now we have defined the classification module which will add an entry to the classification string we need to define an output module to subsequently interpret this new addition. Again create another python file as defined below and copy and paste the relevant code.

```
nano MinLenOutput.py
```

```

def MinLen(ClassificationKeys, MinLenGuide, SC):

	# Extract MinLen classification from list
	# which should be of length 1.
	MinLen = int(ClassificationKeys[0].split(':')[-1])

	# Acording to the MinLength guide determine if the value
	# obtained falls below or above the threshold for a successful
	# reaction and set output variable accordingly
	ReactionPass = {'RS':1}
	if MinLen < MinLenGuide['Threshold']:
		ReactionPass['RS'] = 0

	return ReactionPass

```

After defining the relevant custom modules we can need to add these modules to the PrimedInclusivity tool. To do this we first have to create a config json file as follows:




```
nano Tutorial_PIConfigVal.json

```

**Note** - Remember to exchange the Local Path to PrimedInclusivity as defined in the json file.


```
{
  "PIConfig": {
    "Classification": [
      "<Local Path to PrimedInclusivity>/PrimedInclusivity/pkgs/Classification/DefaultClassification.py",
      "MinLenClassification.py"
    ],
    "Output": [
      "<Local Path to PrimedInclusivity>/PrimedInclusivity/pkgs/Output/DefaultOutput.py",
      "MinLenOutput.py"
    ]
  }
}``
```

After successfully creating the PrimedInclusivity configuration file then we can trigger the confirguation which will add the new minimum length custom modules to PrimedInclusivity for use in downstream analysis:

```

python PIConfig -CF Tutorial_PIConfigVal.json

```

Now configuration is complete we are ready to run our analysis. To achieve this we must define our output guide as follows:

```
nano Output_Guide.json

```

```
{"Output Engine":
  {
    "Output Variables":
  {
    "RS": {"Description": "Reaction Success",
         "Reference_Value": 1,
         "Binding_Combination": "Max",
         "Sample_Combination": "Max",
         "Set_Combination": "Min"
       },

    "PB": {"Description": "PerfectBinding",
         "Reference_Value": 1,
         "Binding_Combination": "Max",
         "Sample_Combination": "Max",
         "Set_Combination": "Min"}


  },

  "Output Functions":
  {
    "MinLen": {"Threshold":18},

     "PB": {"0": 0,
            "1": 1}

  }
  }
}

```











Next we can run the command below. The (OT) parameter has been set to (A) ensuring all analysis tables are exported:

```

python PrimedInclusivity -i Tutorial_Screen \
                        -v Target.vcf.gz \
                        -t VirusA.fasta \
                        -p Primers.csv \
                        -s Sets.csv \
                        -o Tutorial_Output/ \
                        -OG Output_Guide.json
                        -OT A

```

This will run the analysis and export all results files to the directory Tutorial_Output which will be created in your current location. First things first we should check the log file to ensure the analysis has run successfully. It should be similar to:


```
06/07/2022 12:57:13 PM : PrimedInclusivity Run: Tutorial_Screen
06/07/2022 12:57:13 PM : Database created
06/07/2022 12:57:13 PM : Samples Identified: 12
06/07/2022 12:57:13 PM : Sets Identified: 1
06/07/2022 12:57:13 PM : Representation file added
06/07/2022 12:57:13 PM : Primer Binding Sites Extraction: Initiated
06/07/2022 12:57:15 PM : Primer Binding Sites Extraction: Completed
06/07/2022 12:57:15 PM : Calculating Output Metrics: Initiated
06/07/2022 12:57:15 PM : Calculating Output Metrics: Completed
06/07/2022 12:57:15 PM : PrimedInclusivity Run Complete!
06/07/2022 12:57:15 PM : If useful please cite.
```

After inspecting the log file to confirm the analysis run successfull, take a few minutes to explore the output tables. The final output should match:

```
SetID,Primers_Included,Unadjusted_RS,Adjusted_RS,Unadjusted_PB,Adjusted_PB
Tutorial_Set_1,FP_1:RP_1,0.66,0.86,0.66,0.86


```
