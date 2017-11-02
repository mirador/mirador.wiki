## Increasing memory available to Mirador

Mirador comes with a default setting in which up to 1 GB of memory (RAM) can be used to load data. This is enough in most situation, but if you start loading up files with more than 500,000 rows, you may end up getting an error saying that there is not enough memory to load your dataset.

The solution is to increase the maximum amount of memory that the system can allocate to Mirador by editing a config.json file that is located inside Mirador's application package.

On Windows, this file should be alongside the Mirador executable, which would be inside "Program Files/Mirador" if you used the installer, or in some custom location if you are using the zip package. On macOS, right click on the Mirador application bundle (which you will find inside the system's Application folder), right click to get to the "Show Package Contents", and then navigate to Contents/Resources, where the json file should be located. In the case of Linux, you will find it next to the startup script. 

After opening config.json with any text editor of your preference, you should see something like this:

```
{
  "classPath": [
    "mirador.jar"
  ],
  "mainClass": "mirador.app.Mirador",
  "vmArgs": [
    "-Xmx1G"
  ]
}
```

The parameter in question is "-Xmx1G", which you can change to a higher value, which should be lower than the maximum amount of physical memory on your computer.

## Controlling number of data points used in plots

The three types of plots in Mirador (scatterplots, histograms, and eikosograms) require some processing of the data in order to show the final result. The larger the dataset is, the longer it would take to Mirador to process the data and to generate the plots, which in turn could affect the usability and the interactive exploration. On the other hand, using as many data points as possible results in a more accurate plots. 

It is possible to balance the need for fast rendering of the plots with the accuracy of them by setting two parameters: the initial subsample size ("samplesize"), and the maximum time that the rendering of a single plot can take ("plottime"). When a new dataset is open, Mirador will assign up to samplesize data points to calculate each plot, and will adaptively adjust this number until the time it takes to generate a plot falls below plottime. These parameters can be set in the master preferences file that is stored inside the Mirador subfolder in the documents folder, named preferences.cfg (note that plottime must be given in milliseconds):

```
missing.string=?
missing.threshold=MISS_80
binning.algorithm=POISSON
correlation.pvalue=P0_05
correlation.algorithm=GAMMA_TEST
correlation.sorting=PVALUE
correlation.surrogates=100
correlation.threshold=0.001
dates.parse=yyyy-MM-dd
dates.print=d MMM, yyyy
examples.copy=false
performance.samplesize=1000000
performance.plottime=500
```

These parameters can also be set in the individual project by editing the corresponding .mira file. 

## Setting plot appareance

The size (width/height) of the plots in Mirador can be set in the preferences.cfg file using the width, height and color parameters:

```
...
plot.width=200
plot.height=200
plot.color=#278DD2
```

You have to restart Mirador after making changes in these parameters.