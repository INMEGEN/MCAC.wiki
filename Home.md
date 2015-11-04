# Some ideas about an HT-seq Python API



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




With some info about the queue we could generate necessary scripts from templates.

     s.queue = {'type' = 'htcondor',
                'cores_per_job' = '32',
                'append' = 'require = Machine = notron' }

     s.create_all_scripts()



For flexibility, some defaults could be overriden.

     s.create_qualimap_scripts(outdir='/tmp',
                               queue_type='lsf')

     s.create_fastqc_scripts()


LSF scripts may be run thru an Python API: https://github.com/PlatformLSF/platform-python-lsf-api

HTcondor also has an API.

Perhaps in localhost mode stuff could be run using Sh.

     s = Sample('DM23')

     s.fastqc()
     s.qualimap()

     s.alignReads()




By the way, it may be a good Idea to configure dynamic slots to allow for multithread jobs. 

Dynamic Slots: un slot dinamico con 32 cpus, los jobs deben pedir cuantos cpus quieren. Asi un job puede usar los 32.

http://research.cs.wisc.edu/htcondor/manual/v7.8/3_5Policy_Configuration.html#SECTION004510000000000000000
