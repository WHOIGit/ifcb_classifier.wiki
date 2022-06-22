## Output Options
As a result of training, several review files are created in addition to the trained model file. The following options allow a user change the default output settings pf model training. 

Many of the options below allow for _formatting tags_, whereby certain keywords in curly braces get replaced by their corresponding variable value. A common one for example is `{TRAINING_ID}`, where the training id specified by the 3rd neuston_net TRAIN positional argument (`neuston_net.py TRAIN SRC MODEL TRAINING_ID`) replaces the variable name and curly braces at runtime. 

```
Output Options:
  --outdir OUTDIR       Default is "training-output/{TRAINING_ID}"
  --model-id ID         Set a specific model id. Patterns {TRAIN_DATE} and {TRAIN_ID} are recognized. Default is "{TRAIN_ID}"
  --epochs-log ELOG     Specify a csv filename. Includes epoch, loss, validation loss, and f1 scores.
                        Default is "epochs.csv".
  --args-log ALOG       Specify a human-readable yml output filename containing all user-specified 
                        and default training parameters. Default is "args.yml".
  --results FNAME [SERIES ...]
                        FNAME: Specify a validation-results filename or pattern. 
                               Valid patterns are: "{epoch}". Accepts .json .h5 and .mat file formats.
                        SERIES: Data to include in FNAME file. 
                                The following are always included and need not be specified: 
                                    model_id, timestamp, class_labels, input_classes, output_classes.
                                Options are: image_basenames image_fullpaths
                                             output_scores output_winscores 
                                             confusion_matrix
                                             classes_by_{count|f1|recall|precision}
                                             {f1|recall|precision}_{macro|weighted|perclass} 
                                             {counts|val_counts|train_counts}_perclass
                        --results may be specified multiple times in order to create different files. 
                        If not invoked, the default options are:
                            FNAME = results.mat
                            SERIES = image_basenames output_scores counts_perclass 
                                     confusion_matrix f1_perclass f1_weighted f1_macro
```


### Output Directory (`--outdir`)
Outdir specifies the output directory for all media produced by a neuston_net TRAIN. It defaults to "training-output/{TRAINING_ID}". If the directory path is not an absolute path, the directory path is considered to be relative to the current working directory neuston_net.py was invoked from. If the directory specified doesn't exist, it will be created.

Available formatting tags are: 
* `{TRAIN_DATE}` - the date training was initiated in "YYYY-MM-DD" format.
* `{TRAINING_ID}` - the training id specified by the 3rd neuston_net TRAIN positional argument (`neuston_net.py TRAIN SRC MODEL TRAINING_ID`)


### Model ID (`--model-id`)
The filename as well as the internally stored name of the output model. Model ID can further be used as a formatting tag during _neuston_net RUN_.
By default this is "{TRAIN_DATE}__{TRAINING_ID}". This will result in a model file with a filename such as `2021-12-21__SomeParticularTrainingName.ptl`

Available formatting tags are: 
* `{TRAIN_DATE}` - the date training was initiated in "YYYY-MM-DD" format.
* `{TRAINING_ID}` - the training id specified by the 3rd neuston_net TRAIN positional argument (`neuston_net.py TRAIN SRC MODEL TRAINING_ID`)


### Logs (`--args-log` and `--epochs-log`)
* `args.yml` - The Args log is a yaml file that captures the input parameters of a training run. The filename can be changed using the `--args-log` flag.
* `epochs.csv` - The Epochs log is a csv file that captures the performance (loss for training and validation datasets) of a model across its training epochs. The filename can be changed using the `--epochs-log` flag.


### Results File (`--results`)
Besides the model and the log files, one (or more) results file is produced by neuston_net TRAIN. A results file features the classification output of the model's best-epoch against the Validation dataset, as well as many other possible summary statistics. The output flag follows the following pattern:

> `--results FNAME [SERIES ...]`

Where FNAME is result file's filename, and SERIES is a list of possible values and statistics to include. 

#### FNAME Output Format 
FNAME recognizes `.mat`, `.h5` and `.json` as viable output formats. Additionally, `{epoch}` is recognized as a valid formatting tag; this would allows for the results of multiple epochs or best-epochs or to be later be compared. 

#### Available SERIES to include in results file
* `` - 
* `` - 

#### Creating multiple result files
You may want to do this to output different file formats at the same time, and-or specify different series to different files. 
--> show how


