# **PrimedInclusivity Tutorial**

------------------

**Note** - *This page is under development.*

-------------------
Brainstorming stages (Delete When Ready)

* Expand each file section to highlight why each file is required etc and link back to an explanation of the paper.

* Expand results section to provide a full break down of the variant sites identified and highlight the mismatches found.

* Highlight why CE is needed in the variable name.  

-----------------------

The following tutorial will walk through the assessment of an RPA primer set and the creation of custom modules. A copy of all files created during this tutorial can be found at **Tutorial Files**


First we shall create a new directory and download the relevant target sequence (VirusA) and associated multi-sample VCF representing known population diversity.

```
mkdir PI_Tutorial
cd ./PI_Tutorial

wget <githublink> # Fasta Sequence
wget <githublink> # VCF
wget <githublink> # VCF Index

```

To define the primer set of interest please create the following files:


**Primers.csv**
```
PrimerID,PrimerSeq,BindingChromo,BindingSite,Sense
FP_1,CTCAGTTTGCCTGTTTTACAGGTTCGCGAC,VirusA,310,+
RP_1,GATCGGCGCCGTAACTATGGCCACCAGCTC,VirusA,653,-
```

**Sets.csv**
```
SetID,Primers_Included
Tutorial_Set_1,FP_1:RP_1
```


Now the relavent primer set and target of interest have been defined we can take a closer look at the multi-sample VCF to be utilised.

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

From the VCF file we can see that across the 12 samples included, two variant sites. An 3bp deletion which overlaps with the forward primer binding site and a 1bp deletion which overlaps with the reverese primer binding site. As such for both the forward and reverse primers we would expect two binding site variants to exist within in the population.


**Custom Module Addition**

Beyond simply classifying the presence or absence of complete complementarity, we could expand the assessment by including a minimum length threshold, regarding complementary binding for the primer-teplate complex assuming it is 3' anchored. This is typically ~18bp for RPA reaction. As such we can add custom classification and output modules to be used in the relative engines.


Create a new python file to define the new classification module.


```
nano MinLenClassification.py

```

Subsequently copy and paste the code below into the new module. <Provide breakdown of code and why CE_ nomeclature is necessary>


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

**Note** - Remeber to exchange the Local Path to PrimedInclusivity as defined in the json file.


```
nano Tutorial_PIConfigVal.json

```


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
Tutorial_Set_1,FP_1:RP_1,0.6666666666666666,0.6666666666666666,0.6666666666666666,0.6666666666666666


```
