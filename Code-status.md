The current version of the code is a simplified implementation and does not use the following gchem functions
* gchem_fields_load.F (external forcing)
* gchem_check.F (check compatibility)
* gchem_write_pickup.F
* gchem_output.F

completed:
* gchem_readparms.F
* GCHEM.h
* gchem_init_fixed.F
* gchem_tr_register.F
* gchem_forcing_sep.F

to do:
* gchem_init_vari.F
* bats_bio.f --- need to update other functions to track cellular C, N, and P separately
* find bioparams file to read in

To update in bats folder
* BATS_VARS.h is currently copied from BLING