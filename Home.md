# Some ideas about an HT-seq Python API

     s = Sample('DM23')

     s.fastqc()
     s.qualimap()

     s.alignReads()



     {'id': 'SDM23',
     'root_dir': '/path/to/run',
     'fastq': ['fastq/r1.fq.gz', 'fastq/r2.fq.gz'],
     }



     s = Study('mcac_exm_ii')

     s.paths = {
     'bwa' = '/path/to/bwa',
     'GATK' = '/path/to/GATK.jar',
     'java' = '/path/to/java',
     'samtools' = '/path/to/samtools',
     'vep' = '/path/to/variant_effect_predictor.pl',
     }


     s.discover_paths()

     s.root = '/path/to/mcac_exm_ii'
     s.fastqs = [('fastq/exm1_r1.fq.gz', 'fastq/exm1_r2.fq.gz'),
                 ('fastq/exm2_r1.fq.gz', 'fastq/exm2_r2.fq.gz')]






     s.queue = {'type' = 'htcondor',
                'cores_per_job' = '32',
                'append' = 'require = Machine = notron' }

     s.create_all_scripts()





     s.create_qualimap_scripts(outdir='/tmp',
                               queue_type='lsf')

     s.create_fastqc_scripts()




Dynamic Slots: un slot dinamico con 32 cpus, los jobs deben pedir cuantos cpus quieren. Asi un job puede usar los 32.

http://research.cs.wisc.edu/htcondor/manual/v7.8/3_5Policy_Configuration.html#SECTION004510000000000000000
