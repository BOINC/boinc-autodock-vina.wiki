# Molecular docking with Autodock4, Vina and Vinardo on BOINC Central

This page explains how to perform molecular docking using [AutoDock4](https://autodock.scripps.edu/), [Vina](https://vina.scripps.edu/), and [Vinardo](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0155183) on [BOINC Central](https://boinc.berkeley.edu/central/).

1. [Setting Up BOINC Central for Molecular Docking](#setting-up-boinc-central-for-molecular-docking)
1. [Submitting AutoDock4 Jobs](#submitting-an-autodock4-job)
1. [Submitting Vina Jobs](#submitting-a-vina-job)
1. [Submitting Vinardo Jobs](#submitting-a-vinardo-job)
1. [Review Submitted Jobs](#review-submitted-jobs)
1. [Contact](#contact)

We describe a web-based job submission interface.
For Vina, you can also use [Raccoom2](Submitting-Vina-Jobs-using-Raccoon2).

## Setting Up BOINC Central for Molecular Docking
1. **Create an Account**: Visit the [BOINC Central website](https://boinc.berkeley.edu/central/signup.php) and create a free account.
This will allow you to access the platform and submit your molecular docking tasks.
You will be asked to provide some additional information, such as the research you are doing, that allows us to filter out spam accounts.
Every request is manually reviewed, so please be patient if your account is not approved immediately.
2. **Select a molecular docking application**: After logging in, navigate to the ["Job submission"](https://boinc.berkeley.edu/central/submit.php) section and select one of the available molecular docking applications: AutoDock4, Vina, or Vinardo.
Each application has its own strengths and is suitable for different types of docking tasks.
<p align="center">
  <img src="submit.jobs.png" alt="Submit jobs on BOINC Central"/>
</p>

## Batches of jobs

BOINC Central is designed to run 'batches' of jobs.
A batch can contain a single job, or thousands of jobs.

You submit docking jobs to BOINC Central in batches.
For each submission, you supply two directories of files:

* A directory of 'ligand' files
* A directory of 'receptor' (or in the case of Autodock4, 'map') files.

A job is created for each combination of a ligand file and a receptor file.

## Submitting AutoDock4 jobs

**Watch the video tutorial**
<p align="center">
  <a href="https://www.youtube.com/watch?v=NJ8sxnipMUs">
    <img src="https://img.youtube.com/vi/NJ8sxnipMUs/0.jpg" alt="AutoDock4 Logo"/>
  </a>
</p>

1. **Prepare Input Files**: Prepare a zip archive with receptor maps and a zip archive with ligand files.
The receptor maps should be in the format required by AutoDock4:
for each map, a .pdbqt file,
and possibly additional files ('.map', '.glg', '.gpf', '.fld', '.xyz')
with the same base name.
The ligand files should be in PDBQT format.
Example .zip files:
   - [Receptor maps](samples/ad4/ad4_receptor_maps.zip)
   - [Ligand files](samples/ad4/ad4_ligand.zip)
    <p align="center">
     <img src="ad4_input_files.png" alt="Input files for AutoDock4"/>
    </p>
2. **Upload Input Files**: In the ["Job submission"->"File sandbox"](https://boinc.berkeley.edu/central/sandbox.php) section, upload zip files containing your receptor maps and ligand files.
3. **Submit the Job**: Go to the ["Job submission"->"Submit jobs"](https://boinc.berkeley.edu/central/submit.php) section, select AutoDock, and fill in the required fields:
   - **Maps**: Select the zip file containing your receptor maps.
   - **Ligands**: Select the zip file containing your ligand files.

    All other fields can be left as default. Click the "OK" button to start the docking job.
<p align="center">
  <img src="ad4_submit_page.png" alt="Submit AutoDock4 job on BOINC Central"/>
</p>

## Submitting a Vina Job

**Watch the video tutorial**
<p align="center">
  <a href="https://www.youtube.com/watch?v=ypBh-Sw_jTg">
    <img src="https://img.youtube.com/vi/ypBh-Sw_jTg/0.jpg" alt="Vina Logo"/>
  </a>
</p>

1. **Prepare Input Files**: Prepare a zip archive with receptor maps and a zip archive with ligand files.
The receptor maps should be in the format required by Vina,
and the ligand files should be in PDBQT format.
Here are the example files you can use:
   - [Receptor maps](samples/vina/vina_receptor.zip)
   - [Ligand files](samples/vina/vina_ligand.zip)
    <p align="center">
     <img src="vina_input_files.png" alt="Input files for Vina"/>
    </p>

2. **Upload Input Files**:
In the ["Job submission"->"File sandbox"](https://boinc.berkeley.edu/central/sandbox.php) section,
upload zip files containing your receptor and ligand files.

3. **Submit the Job**: Go to the ["Job submission"->"Submit jobs"](https://boinc.berkeley.edu/central/submit.php) section,
select Vina, and fill in the required fields:
   - **Receptor**: Select the zip file containing your receptor maps.
   - **Ligands**: Select the zip file containing your ligand files.
   - **Center**: Specify the center of the docking box (Angstrom) in the format `x,y,z` (e.g., `0,0,0`).
   - **Size**: Specify the size of the docking box (Angstrom) in the format `x,y,z` (e.g., `20,20,20`).

    All other fields can be left as default.
    Click the "OK" button to start the docking job.
   <p align="center">
     <img src="vina_submit_page.png" alt="Submit Vina job on BOINC Central"/>
   </p>

## Submitting a Vinardo Job

**Watch the video tutorial**
<p align="center">
  <a href="https://www.youtube.com/watch?v=dGiZbEje-Ok">
    <img src="https://img.youtube.com/vi/dGiZbEje-Ok/0.jpg" alt="Vinardo Logo"/>
  </a>
</p>

1. **Prepare Input Files**: Prepare zip archive with receptor maps and zip archive with ligand files.
The receptor maps should be in the format required by Vinardo, and the ligand files should be in PDBQT format.
Here are the example files you can use:
   - [Receptor maps](samples/vinardo/vinardo_receptor.zip)
   - [Ligand files](samples/vinardo/vinardo_ligand.zip)
    <p align="center">
     <img src="vinardo_input_files.png" alt="Input files for Vinardo"/>
    </p>

2. **Upload Input Files**: In the ["Job submission"->"File sandbox"](https://boinc.berkeley.edu/central/sandbox.php) section, upload zip files containing your receptor and ligand files.
3. **Submit the Job**: Go to the ["Job submission"->"Submit jobs"](https://boinc.berkeley.edu/central/submit.php) section, select Vinardo, and fill in the required fields:
   - **Receptor**: Select the zip file containing your receptor maps.
   - **Ligands**: Select the zip file containing your ligand files.
   - **Center**: Specify the center of the docking box (Angstrom) in the format `x,y,z` (e.g., `0,0,0`).
   - **Size**: Specify the size of the docking box (Angstrom) in the format `x,y,z` (e.g., `20,20,20`).

    All other fields can be left as default.
    Click the "OK" button to start the docking job.
   <p align="center">
     <img src="vinardo_submit_page.png" alt="Submit Vinardo job on BOINC Central"/>
   </p>

## Review Submitted Jobs
After submitting your jobs,
you can monitor their progress in the ["Job submission->Job status"](https://boinc.berkeley.edu/central/submit.php?action=status) section.
Here, you can see the status of your jobs,
including whether they are running, completed, or failed.
You can also view the results of completed jobs and download the output files.
After you got the results and saved them locally, you can retire the batch.
This will remove the batch and all jobs within it, including the results.
<p align="center">
  <img src="job_status.png" alt="Job status on BOINC Central"/>
</p>

## Contact
If you have any questions or need assistance with BOINC Central,
you can contact us via the
[BOINC Central forum](https://boinc.berkeley.edu/central/forum_index.php)
or by [email](https://boinc.berkeley.edu/anderson/).
In case of any issues,
please report them on the
[GitHub repository](https://github.com/BOINC/boinc-apps/issues).
