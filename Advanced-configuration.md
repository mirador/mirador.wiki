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