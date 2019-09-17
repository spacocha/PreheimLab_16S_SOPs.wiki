# Welcome to the PreheimLab_16S_SOPs wiki! 
_Note: This page is under construction 09/12/19_

This project is designed to make 16S analysis in the Preheim lab fast and easy on MARCC, with minimal errors and headaches because problems are documented and recorded as they arise.

## **Who should use this set of scripts?**
This set of scripts is for use in the Preheim lab only! Although this set of scripts is available for anyone to use, they as specifically designed to work with our computing system. Thus, while you are welcome to use the scripts, you may find the are not as helpful if you don't have a similar computing system.

## **How should I use this repository?**
Please follow these steps in order to best make use of this resource and contribute to the best and most functional pipeline for 16S rRNA analysis.

### Step 1: Download and archive your raw sequence data
Download sequences into the data folder and also onto the lab Sequence Backup hard drive. Protocols for this can be found in the JHBox PreheimLab_material -> Computational Resources -> Data Download and Archiving

### Step 2: Fork this repository for each project
If you have not already done so, make a github account. This way, you can also contribute to the up-keep of this set of scripts. With your github account, you can fork this repository, then clone your version onto MARCC. This way, you will make a record of your analysis for publication, you can also potentially contribute to updating this file, if something needs to be fixed or updated. 
To get git on MARCC:

`ml git`

To clone you repository, copy the link and clone (or you can clone directly from this repo, but you won't be able to keep track of your changes on github):

`git clone https://github.com/spacocha/PreheimLab_16S_SOPs.git`

Now you can enter into the folder that was just created and use the scripts and files associated with this analysis.

### Step 3: Set -up your data folder
You will find a data folder in the git repository. This is where you should cp raw sequence files that will be used. I don't recommend linking to the archived data, in case you accidentally edit or remove it. Instead, just copy the files to the data with the following structure. DO NOT ADD THE DATA FILES TO THE GIT REPOSITORY

Foreach sequencing run, copy the sequencing folder, or at least all of the important files to a folder of the same name in data. This should include the mapping file, which should be validated with google sheets Keemei plug in from QIIME2. See QIIME2 for details (https://keemei.qiime2.org/). You should also make sure that you know if the barcodes are in the forward or reverse complement orientation. An easy check for this is to choose a barcode from the mapping file and check the how many times there is a hit in both forward and reverse complement of the barcode. Choose the one with the largest total number (should be very obvious).

### Step 4: Set up the analysis folder
You will also find an analysis folder in the git repository. This is where you should make folders based on which analysis you will do. For each sequencing run in the dataset, make a new directory and run either emp_single or emp_paired sequence analysis. Both have specific instructions about how to set up the analysis folder. Look at the README files in analysis for specific directions. The best strategy is to link to the copied data files on scratch or work with hard links using the names required for each type of analysis.

### Step 5: Configure the variables for your specific analysis
Each script comes with it's own configuration file, where user specific information is added. Copy this from the main folder into the analysis folder you are working with and edit the variable names according to your specific paths and file names. Most importantly, set up the TMPDIR variable, otherwise it will fail with large files.

You also need to make some of the analyses work with a headless server like MARCC:
Check, does this file exist with the words "backend: Agg" somewhere?

`more $HOME/.config/matplotlib/matplotlibrc`

If not, execute the following one time:

`mkdir -p $HOME/.config/matplotlib/`
`echo "backend: Agg" >> $HOME/.config/matplotlib/matplotlibrc`


### Step 6: Run the analysis 
Path to the script file and you should run it as (e.g.):

`sbatch ../../../scripts/qiime2_merge_sequence_runs.csh`

I've included some important SBATCH variables in the script, including running on lrgmem partition, and for maximum amount of time, which will be appropriate for most jobs. These can be copied to this folder and edited if necessary.

### Step 7: Store you specific scripts and variables on github
Add your variables files to the git and push to the on-line repository

`git add ./analysis/combined_dir/config.txt
git commit -a
git push origin master`

These commands (or similar), will add the ./analysis/combined_dir/config.txt file to the repository, commit it and put it online. This will make publication easier. Any altered scripts should also be tracked.

### Step 8. Report bugs on the issues pages
If you encountered any bugs or issues, submit it as an issue (second tab of this git). If you have a fix, please report it as well. If it's something that needs to be fixed about the files or scripts themselves (e.g. up-dates to available software, bugs), submit a pull request with the changes, or contact me directly to make sure they get changed in the SOP for the rest to use. No need to keep out of date scripts around when you fixed it.

You can also contribute to the wiki or directions. Just let me know what you want to fix.

Thanks!
09/16/19



