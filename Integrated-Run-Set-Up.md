# Configuring Integrated Runs

Urbansim and Soundcast can be run in tight integration, such that Urbansim simulates a set of years and pauses while Soundcast uses the latest results to produce travel model results, passing the results back to Urbansim to continue running. This section describes how to set up a machine for integrated use. The following major sections details the steps to create a new machine image. This process was used to create a set of identical existing machines:
* aws-model01
* aws-model03
* aws-model04
* aws-model05

Each server has the same set of software and versions of Python. The folder structure on the E:/ drive is set up to easily work with integrated runs. To populate those folders with a specific set of code, clone the "cloud" repository: https://github.com/psrc/cloud

## Set up Cloud Server
Amazon cloud servers may need to be activated before use. [Click here](https://549412163960.signin.aws.amazon.com/console) to manage runs. See Piset, Suzanne, or Brice for passwords. For initial setup and testing, use a smaller (cheaper instance) like the t2.medium. Go to the EC2 tab and view instances. Right click on the machine to be used and select Instance State -> Start. When moving to production mode, stop this instance and restart as a larger machine (**r4.8xlarge** for integrated runs or **c4.xlarge** for Urbansim-only runs). Log into the AWS server the same as for local machines, using the shared modeler account. 

Note that all inputs are stored on the network drive at `\\file2\e2projects_two\Urbansim\integration` referred to as the **'R' drive** from here on out. 

# Building a Fresh Image

## Install software
* Download and install a specific version of Anaconda's Python packages
    * Tested with Anaconda version 4.3.1 (Python 2.7.13), available at the network location above or from: https://repo.continuum.io/archive/Anaconda2-4.3.1-Windows-x86_64.exe
    * Select default options, except destination folder; install to **C:\Anaconda**
    

* Create an *urbansim* virtual environment
    * Open Anaconda prompt and enter: `conda env create --name model --file R:\urbansim\integration\model-spec.yml`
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

### Install Emme Software and License
* Install Emme exe from `R:\Urbansim\integration\emme435_64b`
    * Install with default settings

* Setup authorization files and keys (currently a huge pain until INRO releases their cloud modeling tools). 
    * Open INRO Software Manager (running in background - a hat icon in the right-bottom of the screen, or open from Emme install directory)
         * On Authorizations tab, Choose Emme -> Add Authorization -> "I'm not online"
         * Enter activation code from Kris
         * Save the authorization request to a network drive and open on your local machine (this is required because the authorization request will not work on AWS machines through the web, and must be generated from the machine that requires authorization.)
        * Open the request file from a local machine and enter Kris's credentials. Kris will receive an email of the authorization file, which should be copied to the server. 
        * Reopen the INRO Software Manager -> Emme -> Add Authorization -> "I already have an authorization file" and select the copied authorization file. 
        * If a license is not available see Step 3 from [this reference](https://github.com/psrc/soundcast/wiki/Cloud-information). Licenses can be used by a single machine at a time and must first be available (deactivated) from one of the on-site servers before they are accessible for AWS machines. 

#### Emme Licenses in Use (7/24/18)
* aws-model01: 10.10.10.208:5170 (modelsrv8)
* aws-model03: 10.10.10.203:5170 (modelsrv3)
* aws-model04: 10.10.10.206:5170 (modelsrv6)
* aws-model05: 10.10.10.205:5170 (modelsrv5)

* Open Emme Desktop and configure settings
    * Tools -> Application Options -> Modeller 
        * Set Python path to: `C:\Anaconda\envs\urbansim`, select Apply and 'Install Modeller Package'
    - Set Toolboxes to include:
        - `%<$ProjectPath>%\standard.mtbx`
        - `%<EmmePath>%\toolboxes\manual.mtbx`

### Setup Soundcast Run Directories
* Copy the entire `soundcast_root` folder (from `R:\Urbansim\integration`) and contents to the `E:\` drive. This folder contains Soundcast code formatted for integrated runs. The Soundcast code is taken from the dev branch on 7-23-18. 

* Travel model skim outputs are stored in the `E:\soundcast_root` directory after a Soundcast run is complete; if not running 2014 or other runs directly, start with an existing file. After all travel models are complete in an integrated run, the following files should exist (note that these skim files can be copied from past runs if needed):
            * 2014-travelmodel.h5
            * 2025-travelmodel.h5
            * 2040-travelmodel.h5
            * 2050-travelmodel.h5

**Note: the following steps are only required if rebuilding soundcast_root from scratch - otherwise skip to the [next section](https://github.com/psrc/urbansim/wiki/Integrated-Run-Set-Up#edit-integrated-config-file)**

* Within  `E:\soundcast_root` create empty directory `src` (folder that contains Soundcast runs):
    * clone **dev** branch of Soundcast for each year to be run (e.g., 2014, 2025, 2040); 2014 can be skipped - see notes above
    * `git clone https://github.com/psrc/soundcast -b dev 2014`
    * `git clone https://github.com/psrc/soundcast -b dev 2025`
    * `git clone https://github.com/psrc/soundcast -b dev 2040`
    * `git clone https://github.com/psrc/soundcast -b dev 2050`
    * Copy the control files (run_soundcast_YYYY.bat) from `R:\Urbansim\integration\src` to `E:\soundcast_root\src`
        * run_soundcast_2014.bat
        * run_soundcast_2025.bat
        * run_soundcast_2040.bat
        * run_soundcast_2040.bat
    * Set all inputs in input_configuration.py to match model years and input sources:
        * scenario_name = '2014'
        * model_year = '2014'
        * main_inputs_folder = 'R:/SoundCast/Inputs/lodes/stay_the_course'
    * Configure file exchange locations
        * `run_integrated = True`
        * `urbansim_skims_dir = r'E:\soundcast_root`
        * `urbansim_outputs_dir = r'E:\opusgit\urbansim_data\data\psrc_parcel\2014SoundCastData\urbansim_outputs'`
        * If run is 2025, 2040, or 2050:
            * `run_daysim_zone_inputs = False`
        * `add_distance_pricing = True`
        * `add_hot_lane_tolls = True`


### Edit Integrated Config File
A specially-formatted Urbansim config file is used to control integrated runs. Note that the above directions are for running Soundcast for all years (2014, 2025, 2040, and 2050). In many cases, 2014 skims will need to only be produced once and can be skipped. Similarly, 2050 travel model results may not always be required. To skip these Soundcast runs, comment out the following codeblock from the Urbansim config file (shown for 2050), including opening tag `<run_description ...>` to closing tag `<run_description>`:

>           <run_description type="dictionary">
>             <daysim_exchange_dir type="string">urbansim_outputs/2050</daysim_exchange_dir>
>             <year type="integer">2050</year>
>             <bank type="list">['2050']</bank>
>             <emme2_batch_file_name type="string">run_soundcast_2050.bat</emme2_batch_file_name>
>           </run_description>

### Starting Run
To start an urbansim run:
* Open Anaconda prompt
* activate the Urbansim virtual environment by typing: `activate urbansim`
* change directories to `E:\opusgit\urbansim\opus_gui`
* Start the Opus program with `python opus.py`
* From Opus, select 'Open Project' and load the integrated config file: `E:\opusgit\urbansim_data\project_configs\psrc_refinement\psrc_parcel_luv_STC_new_sectors.xml`
* From the 'Scenarios' tab, right-click the scenario ("psrc_stc_regional_dm_sc_integration") and select "Run This Scenario"
* On the panel to the right, press "Start Simulation." The run name is displayed next to this and produces data that can be found under the run name in `E:\opusgit\urbansim_data\data\psrc_parcel\runs`
* **Note**: the default config file assumes a 2014 Soundcast will not be run; make sure a skims input file (2014-travelmodel.h5) is stored in `E:\soundcast_root`

### Troubleshooting
- If the config file fails to load (shows nothing in the GUI and reports and error in the prompt):
    - Run the anaconda prompt as an administrator by right clicking on the icon and selecting "Run as administrator"
    - For a more permanent solution to ensure the default is always run as an administrator:
        - Right-click on the command prompt icon to get to properties
        - From the Shortcut window, select Advanced and check "Run as administrator."
- Error Code 60 for adding Emme authorizations:
    - from INRO: "An unknown authorization error occurred. Error code: 60” indicates that there is an access issue on a subfolder boost_interprocess in C:\ProgramData folder (might be hidden). Rename this folder (to for exampleboost_interprocess.issue) and then try adding the authorization files again."
- Permissions issues on the E drive can break the Emme key and stop editing from remote machines. Right click on the E drive and give "Everyone" permission to modify, read&write, etc. (basically everything available). 
- Do NOT run the anaconda prompt as an admin. In some early testing I set the prompt to run automatically as an admin. That should be changed to run in standard mode, for which the folders permissions have been specified (see bullet above).