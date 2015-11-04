# Some ideas about an HT-seq Python API

## Study, the main class

     s = Study('mcac_exm_ii')

     # a paths dictionary for all system dependencies
     s.paths = {
     'bwa' = '/path/to/bwa',
     'GATK' = '/path/to/GATK.jar',
     'java' = '/path/to/java',
     'samtools' = '/path/to/samtools',
     'vep' = '/path/to/variant_effect_predictor.pl',
     }

     # could be auto-populated
     s.discover_paths()

     # setup the study in python
     s.root = '/path/to/mcac_exm_ii'
     s.fastqs = [('fastq/exm1_r1.fq.gz', 'fastq/exm1_r2.fq.gz'),
                 ('fastq/exm2_r1.fq.gz', 'fastq/exm2_r2.fq.gz')]


## Sample objects

A study contains samples, we perform operations on them.

     s = Sample(id='S23')
     s.fastqc()
     s.qualimap()
     s.alignReads()

## Scripts from templates

With some info about the queue we could generate necessary scripts from templates.

     s.queue = {'type' = 'htcondor',
                'cores_per_job' = '32',
                'append' = 'require = Machine = notron' }

     s.create_all_scripts()

For flexibility, some defaults could be overriden.

     s.create_qualimap_scripts(outdir='/tmp',
                               queue_type='lsf')

     s.create_fastqc_scripts()


## Serialize to JSON for version control

Studies could be serialized using jsonpickle, and kept in github.
https://pypi.python.org/pypi/jsonpickle/0.4.0




## Queue usage

LSF scripts may be run thru an Python API: https://github.com/PlatformLSF/platform-python-lsf-api

HTcondor also has an API. By the way, it may be a good Idea to configure dynamic slots to allow for multithread jobs. Maybe split all cpus into two dynamic slots.

http://research.cs.wisc.edu/htcondor/manual/v7.8/3_5Policy_Configuration.html#SECTION004510000000000000000

localhost mode would run stuff using Sh. Is it a good idea to run python+sh on execute nodes?


