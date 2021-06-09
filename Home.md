Steps for running DBN brain age prediction tool on MiM data

~ need to make sure Skull_Stripped T1 (this is done via preprocess_fmri.sh (MiM_Shell repo)

Steps for running DBN model
1) ./DeepBrainNet/Script/shell/register_structural_flirt.sh <subject_id>
2) sbatch ./DeepBrainNet/Script/shell/DBN_MiM.sh
