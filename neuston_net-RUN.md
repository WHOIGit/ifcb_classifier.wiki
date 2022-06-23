## Running a Trained Model
Once a .ptl model is trained with `neuston_net TRAIN`, it can be used with `neuston_net RUN` to perform inference on ifcb bins and unlabeled images. As output, the command creates one or more classification result files containing the each image's determined class, confidence score, and other run/model metadata.

### Usage

`neuston_net.py RUN path/to/DATA path/to/MODEL RUN_ID`

```
usage: neuston_net.py RUN [-h] [--type {bin,img}] [--outdir OUTDIR] [--outfile OUTFILE] 
                          [--filter IN|OUT [KEYWORD ...]] [--clobber] SRC MODEL RUN_ID

positional arguments:
  SRC                   Resource(s) to be classified. Accepts a bin, an image, a text-file, or a directory. 
                        Directories are accessed recursively
  MODEL                 Path to a previously-trained model file
  RUN_ID                Run ID. Used by --outdir

optional arguments:
  -h, --help            show this help message and exit
  --type {bin,img}      File type to perform classification on. Defaults is "bin"
  --outdir OUTDIR       Default is "run-output/{RUN_ID}/v3/{MODEL_ID}"
  --outfile OUTFILE     Name/pattern of the output classification file. 
                        If TYPE==bin, files are created on a per-bin basis. 
                        OUTFILE must include "{BIN_ID}", which will be replaced with the a bin's id. 
                        A few patters are recognized: {BIN_ID}, {BIN_YEAR}, {BIN_DATE}, {INPUT_SUBDIRS}. 
                        A few output file formats are recognized: .json, .mat, and .h5 (hdf). 
                        Default for TYPE==bin is "D{BIN_YEAR}/D{BIN_DATE}/{BIN_ID}_class.h5"; 
                        Default for TYPE==img is "img_results.json".
  --filter IN|OUT [KEYWORD ...]
                        Explicitly include (IN) or exclude (OUT) bins or image-files by KEYWORDs. 
                        KEYWORD may also be a text file containing KEYWORDs, line-deliminated.
  --clobber             If set, already processed bins in OUTDIR are reprocessed. 
                        By default, if an OUTFILE exists already the associated bin is not reprocessed.

```

### Running Inference on IFCB Bins
...


### Running Inference on Images
...


