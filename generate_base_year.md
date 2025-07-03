This file will create the MHN output directory`mfhrn_programs/output/1_MHN` if it is not already there, and if it is already there it will delete it and recreate it again. This ensures that you have a clean output directory which is not affected by previous runs of the program. 

Once the MHN output directory is created, `input/MHN.gdb` will be copied into it with the name `MHN_{base_year}.gdb`. 