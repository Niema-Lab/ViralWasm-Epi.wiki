This page has details related to the administration of ViralWasm-Epi (e.g. updating).

# Update ViralMSA / Add Reference Genomes
ViralWasm-Epi pulls reference genomes from ViralMSA, so to add new reference genomes (or to update ViralMSA itself), I simply need to do the following:

1. Add the reference genome to ViralMSA
  1. Add the new entry to the `REFS` dictionary: https://github.com/niemasd/ViralMSA/blob/aca5c5e7a448a8da989673429508a758b6cff78e/ViralMSA.py#L58-L83
  2. Add the new entry to the `REF_NAMES` dictionary: https://github.com/niemasd/ViralMSA/blob/aca5c5e7a448a8da989673429508a758b6cff78e/ViralMSA.py#L84-L127
  3. Add the reference genome sequence (FASTA) and Minimap2 index (MMI) to the `ref_genomes` directory: https://github.com/niemasd/ViralMSA/tree/master/ref_genomes
2. Run the [`update-viralmsa.yml`](https://github.com/Niema-Lab/ViralWasm-Epi/actions/workflows/update-viralmsa.yml) GitHub Action workflow, which runs the [`update-viralmsa.sh`](https://github.com/Niema-Lab/ViralWasm-Epi/blob/master/scripts/update-viralmsa.sh) script, which updates `ViralMSA.py` and gets the latest `ref_genomes` folder