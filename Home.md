# Welcome to the PreheimLab_16S_SOPs wiki! 
_Note: This page is under construction 09/12/19_

This project is designed to make 16S analysis in the Preheim lab fast and easy on MARCC, with minimal errors and headaches because problems are documented and recorded as they arise.

## **Who should use this set of scripts?**
This set of scripts is for use in the Preheim lab only! Although this set of scripts is available for anyone to use, they as specifically designed to work with our computing system. Thus, while you are welcome to use the scripts, you may find the are not as helpful if you don't have a similar computing system.

## **How should I use this repository?**
Please follow these steps in order to best make use of this resource and contribute to the best and most functional pipeline for 16S rRNA analysis.

### Step 1: Download and archive your raw sequence data
Download sequences into the data folder and also onto the lab Sequence Backup hard drive. Protocols for this can be found in the JHBox PreheimLab_material folder under Computational Resources -> Data Download and Archiving

### Step 2: Clone this repository
If you have not already done so, make a github account. This way, you can also contribute to the upkeep of this set of scripts. With your github account, you can fork this repository, then clone your version onto MARCC. This way, you will make a record of your analysis for publication, you can also potentially contribute to updating this file, if something needs to be fixed or updated. 
To get git on MARCC:

`ml git`

To clone you repository, copy the link and clone (or you can clone directly from this repo, but you won't be able to keep track of your changes on github):

`git clone https://github.com/spacocha/PreheimLab_16S_SOPs.git`

Now you can enter into the folder that was just created and start to follow the directions in the README files.

### Step 3: Set -up your computational environment for this analysis
You will find a data folder in the git repository. This is where you should cp raw sequence files that will be used. I don't recommend linking to the archived data, in case you accidentally edit or remove it. Instead, just copy the files to the data with the following structure. DO NOT ADD THE DATA FILES TO THE GIT REPOSITORY

Foreach sequencing run, copy the sequencing folder, or at least all of the important files to a folder of the same name in data. This should include the mapping file, which should be validated with google sheets Keemei plug in from QIIME2. See QIIME2 for details (https://keemei.qiime2.org/).


