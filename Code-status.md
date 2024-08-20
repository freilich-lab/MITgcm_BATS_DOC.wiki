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
* bats_bio.f

to do:
* gchem_init_vari.F (check initialization)
* find bioparams file to read in
* update other functions to track cellular C, N, and P separately
* update Tdat to use model temperature (in bats_bio.f)
* update rlt to light (in bats_bio.f)
* might not need to track DVMZ c, n, and p separately

To update in bats folder
* BATS_VARS.h is currently copied from BLING