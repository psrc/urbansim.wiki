# Integrated Run Set-Up

Urbansim and Soundcast can be run in tight integration, such that Urbansim simulates a set of years and pauses while Soundcast uses the latest results to produce travel model results, passing the results back to Urbansim to continue running. The following steps describe how to set up a new machine for integrated use.

## Set up Cloud Server
Amazon cloud servers may need to be activated before use. [Click here](https://549412163960.signin.aws.amazon.com/console) to manage runs. See Piset, Suzanne, or Brice for passwords. For initial setup and testing, use a smaller (cheaper instance) like the t2.medium. Go to the EC2 tab and view instances. Right click on the machine to be used and select Instance State -> Start. When moving to production mode, stop this instance and restart as a larger machine (r4.xlarge). Log into the AWS server the same as for local machines, using the shared modeler account. 

Note that all inputs are stored on the network drive at `\\file2\e2projects_two\Urbansim\integration`

## Install software
* Download a specific version of Anaconda's Python packages
    * Tested with Anaconda version 4.3.1 (Python 2.7.13), available at the network location above or from: https://repo.continuum.io/archive/Anaconda2-4.3.1-Windows-x86_64.exe
    * Select default options, except destination folder; install to **C:\Anaconda**
    

* Create an *urbansim* virtual environment
    * Open Anaconda prompt and enter: `conda env create --name urbansim --file R:\urbansim\integration\urbansim-spec.yml`

* Install Git
    * install defaults from `R:\Urbansim\integration\Git-2.18.0-64-bit.exe`

* Install Urbansim (dev branch), via Git Bash
    * Create directory `E:\opusgit` and change to directory in Anaconda prompt 
    * `git clone https://github.com/psrc/urbansim -b dev`
    * `git clone https://github.com/psrc/urbansim_data -b dev`
    * Set Environment Variables  
        * from System Properties -> Environment Variables -> User variables for Modeller -> New
            * `OPUS_HOME=E:\opusgit\urbansim_data`
            * `OPUS_DATA_PATH=E:\opusgit\urbansim_data\data`
            * `PYTHONPATH=E:\opusgit\urbansim`
    * **Restart Anaconda prompt** to refresh environmental variables
    * Confirm Urbansim install from Anaconda prompt:
        * `activate urbansim`
        * `python urbansim\opus_gui\opus.py` should start the Urbansim GUI

* Install Emme software and keys
* [Configure Emme software ](https://github.com/psrc/soundcast/wiki/Soundcast-Install#emme-setup)
    - Install Modeller Python path to: C:\Anaconda\envs\urbansim
    - Make sure Toolboxes are set to include:
        - %<$ProjectPath>%\standard.mtbx
        - %<EmmePath>%\toolboxes\manual.mtbx
* [Check for .NET](https://github.com/psrc/soundcast/wiki/Soundcast-Install#net-framework)
* [Set-up Emme keys](https://github.com/psrc/soundcast/wiki/Cloud-information)

### Setup Soundcast Run Directories
* Soundcast folder structure must be as follows:
    * create empty directory `E:\soundcast_root`
        * travel model skim outputs to be stored here (as available); if not running 2014 directly, start with an existing file. After all travel models are complete in an integrated run, the following files should exist (note that these skim files can be copied from past runs if needed):
            * 2014-travelmodel.h5
            * 2025-travelmodel.h5
            * 2040-travelmodel.h5
            * 2050-travelmodel.h5
            * create empty directory `src` (folder that contains Soundcast runs)
                * clone **dev** branch of Soundcast for each year to be run (e.g., 2014, 2025, 2040); 2014 can be skipped - see notes below
                    * `git clone https://github.com/psrc/soundcast -b dev 2014`
                    * `git clone https://github.com/psrc/soundcast -b dev 2025`
                    * `git clone https://github.com/psrc/soundcast -b dev 2040`
                    * `git clone https://github.com/psrc/soundcast -b dev 2050`
            * Copy the control files (run_soundcast_YYYY.bat) from `R:\Urbansim\integration`
                * run_soundcast_2014.bat
                * run_soundcast_2025.bat
                * run_soundcast_2040.bat
                * run_soundcast_2040.bat

### Configure Soundcast Runs
- Set all inputs in input_configuration.py to match model years and input sources. 
- `run_integrated = True`
- `urbansim_skims_dir = r'E:\soundcast_root'
- `urbansim_outputs_dir = r'E:\opusgit\urbansim_data\data\psrc_parcel\2014SoundCastData\urbansim_outputs'`
- If run is 2025, 2040, or 2050:
    - `run_daysim_zone_inputs = False`
    - `add_distance_pricing = True`
    - `add_hot_lane_tolls = True`


### Use Integrated Config File
A specially-formatted Urbansim config file is used to control integrated runs. Note that the above directions are for running Soundcast for all years (2014, 2025, 2040, and 2050). In many cases, 2014 skims will need to only be produced once and can be skipped. Similarly, 2050 travel model results may not always be required. To skip these Soundcast runs, comment the following codeblock from the Urbansim config file (shown for 2050):

>           <run_description type="dictionary">
>             <daysim_exchange_dir type="string">urbansim_outputs/2050</daysim_exchange_dir>
>             <year type="integer">2050</year>
>             <bank type="list">['2050']</bank>
>             <emme2_batch_file_name type="string">run_soundcast_2050.bat</emme2_batch_file_name>
>           </run_description>