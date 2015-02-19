#### Inputs

- BAMFile (hdfs-files) [$input_bam]
- Min Quality (integer, default: 30) [$min_quality]

#### Outputs

- Read Mapping Quality (hdfs file) [$output_mapqual_dist]
- Coverage (hdfs file) [$output_coverage]

#### Steps

```
## LoadBAM
$R1 = load $input_bam using fi.aalto.seqpig.io.BamLoader('yes'); 

```
```
## QualityFilter
$R2 = FILTER $R1 BY mapqual > $min_quality;
```

```
## UnmappedFilter
$R3 = FILTER $R2 BY not ReadUnmapped(flags) and not IsDuplicate(flags);
```

```
##Coverage
R4_1 = GROUP $R3 BY start/200; 
R4 = FOREACH R4_1 GENERATE group, COUNT($R3); 
STORE R4 into $output_coverage;
```

```
##ReadMappingQuality
R5_1 = FOREACH $R3 GENERATE mapqual; 
R5_2 = GROUP R5_1 BY mapqual; 
R5_3 = FOREACH R5_2 GENERATE group, COUNT($1); 
R5 = ORDER R5_3 BY group; 
STORE R5 into $output_mapqual_dist;
```

#### Dependencies

```
                                               ReadMappingQuality
                                             /
LoadBAM --> QualityFilter --> UnmappedFilter 
                                             \
                                               Coverage 

```
