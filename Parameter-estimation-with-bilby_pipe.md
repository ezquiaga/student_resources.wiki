This page describe how to perform parameter estimation on a cluster with [bilby_pipe](https://pypi.org/project/bilby-pipe/). 
bilby_pipe is a high-level interface to the bilby gravitational-wave inference library. It is designed to be easy to use, and to allow for the easy scaling of analyses from a single laptop to a large cluster. They have a fantastic [documentation](https://lscsoft.docs.ligo.org/bilby_pipe/master/index.html) that you should check out. This is a simplified, step-by-step guide to get you started.

We will assume here that you already have a working installation of bilby_pipe. I recommend using the IGWN conda environment that you can find [here](https://computing.docs.ligo.org/conda/environments/).

Relevant files for this tutorial can be found in the github repository folder [gw_parameter_estimation/bilby_pipe](https://github.com/ezquiaga/student_resources/tree/main/gw_parameter_estimation/bilby_pipe)

## Step 1: Create a configuration file
We provide an example in the github repository: [example_bbh_bilby_pipe.ini](https://github.com/ezquiaga/student_resources/blob/main/gw_parameter_estimation/bilby_pipe/example_bbh_bilby_pipe.ini).

## Step 2: Define the prior file
We provide an example in the github repository: [example_bbh.prior](https://github.com/ezquiaga/student_resources/blob/main/gw_parameter_estimation/bilby_pipe/example_bbh.prior)

## Step 3: Run the analysis
In order to run the analysis you need first to activate the environment where bilby_pipe is installed, for example:
```bash
source activate igwn-py310
```
Then you can run the analysis with the following command:
```bash
bilby_pipe example_bbh_bilby_pipe.ini
```
This will create a directory with the name of the run, and inside it you will find the output of the analysis. 
It will also output in the terminal the command to run the analysis on a cluster, which you can copy and paste. For this example it will something like:
```bash
sbatch output_directory_bbh_example/submit/slurm_bbh_example_master.sh
```
Then bilby_pipe will submit all the relevant jobs. You will notice that your output directory it will start being populated as the analysis progresses. First with the data generation, then with the parameter estimation. 

In the `log_data_generation` folder you can see if the data was generated properly. You can also check for example the SNR in each detector. 

In the `log_data_analysis` folder you can see the progress of the parameter estimation. In particular, in the output file you can see the value `dlogz`that approxiamtely tells you how much the evidence is changing. Your analysis is finished when `dlogz` is smaller than your threshold value. For more information about convergence diagnostics you can check the [bilby documentation](https://lscsoft.docs.ligo.org/bilby/dynesty-guide.html). 

## Step 4: Analyze the results
You can find the results in the `final_results` folder. You can use the `bilby` library to load the results and plot the posterior distributions. 