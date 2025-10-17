If you prefer to use a graphical interface for submitting Vina jobs,
you can use [Raccoon2](https://autodock.scripps.edu/resources/raccoon2/).
Raccoon2 is a user-friendly tool that simplifies the process
of preparing and reviewing Vina receptors and ligands.
Raccoon2 does not support submitting jobs to BOINC Central directly,
but for your convenience we have made a plugin that allows you to submit Vina jobs to BOINC Central directly from Raccoon2.
You can find the plugin [here](https://github.com/BOINC/Raccoon2_BOINC_Plugin).

**Watch the video tutorial**
<p align="center">
  <a href="https://www.youtube.com/watch?v=g7jago5-TvU">
    <img src="https://img.youtube.com/vi/g7jago5-TvU/0.jpg" alt="Vinardo Logo"/>
  </a>
</p>

### Installation
To install the plugin, you need to have Raccoon2 1.5.7 installed
(could be taken from [here](https://ccsb.scripps.edu/mgltools/downloads/))
and plugin downloaded from the
[releases](https://github.com/BOINC/Raccoon2_BOINC_Plugin/releases/tag/v1.0.4)

Then, navigate to the `MGLTOOLS_FOLDER` folder,
and put `raccoon2_boinc_installer.py` there,
where `MGLTOOLS_FOLDER` is the folder where MGLTools is installed.

Finally, you can install the plugin using the following command:

#### Linux/Mac:

```bash
./bin/pythonsh raccoon2_boinc_installer.py install
```

#### Windows:
Before running the command, you need to start `cmd` as an administrator,
then navigate to the `MGLTOOLS_FOLDER` folder.

```bash
python.exe raccoon2_boinc_installer.py install
```

where `MGLTOOLS_FOLDER` is the folder where MGLTools is installed.

### Usage
1. **Open Raccoon2**: Launch Raccoon2 and authenticate with your BOINC Central account.
<p align="center">
  <img src="https://github.com/BOINC/Raccoon2_BOINC_Plugin/raw/master/plugin.png" alt="Raccoon2 with BOINC Central plugin installed"/>
</p>

2. **Prepare Ligands**: You can use the sample ligands provided in the [samples](samples/raccoon2/1iep_ligand.zip) folder.
<p align="center">
  <img src="raccoon2_ligands.png" alt="Raccoon2 ligand preparation"/>
</p>

3. **Prepare Receptors**: You can use the sample receptors provided in the [samples](samples/raccoon2/1iep_receptor.zip) folder.
<p align="center">
  <img src="raccoon2_receptors.png" alt="Raccoon2 receptor preparation"/>
</p>

4. **Configure Docking Parameters**: Set the docking parameters, such as the center and size of the docking box.
<p align="center">
  <img src="raccoon2_config.png" alt="Raccoon2 docking parameters"/>
</p>

5. **Submit Job**: Click the "Submit" button on the Job manager tab to submit the job to BOINC Central.
All your submitted jobs will be listed in the Job manager tab,
and you can monitor their status.
<p align="center">
  <img src="raccoon2_job_manager.png" alt="Raccoon2 job submission page to BOINC Central"/>
</p>

6. **Review Results**: After the job is completed,
you can download the results from the Job manager tab in Raccoon2 and review them later on the Analysis tab.
<p align="center">
  <img src="raccoon2_analysis.png" alt="Raccoon2 job results analysis"/>
</p>
