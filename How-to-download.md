## How to 
* Download the simulator
```bash
     git clone https://github.com/SWOTsimulator/swosimulator 
```

*  Maintain your version of the simulator
To get the last stable version:
```bash
    git checkout master
    git pull origin master
```

To get the last version in development: 
```bash
    git checkout develop
    git pull origin develop
```
* Download example data

WARNING: we had to remove the example data from the input_field directory as we can't (and don't want to) git data that are too large. This data are available under this link: 
 https://swot.jpl.nasa.gov/data/simulator/swotsimulator_largedata.zip

Before running the example:
  - click on swotsimulator_largedata.zip to download the data,
  - unzip the downloaded zipped document
  - copy everything from the unzipped directory into example/input_field directory
  
Note that you only have to do that once when you clone the git swotsimulator repository. Updating the code by doing a 'git pull' won't modify the example data files. 

* Push your code to the simulator github
```bash
    
```


Let us know if you encounter any issue. 