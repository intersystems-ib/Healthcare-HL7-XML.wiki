# Download installation files
* If you have **Ensemble 2014 or greater**, use *master branch*. [Download](https://github.com/intersystems-ib/ITB/archive/master.zip)
* If you have **Ensemble 2013**, use *mant/v2013 branch*. [Download](https://github.com/intersystems-ib/ITB/archive/mant/v2013.zip)

# Unzip installation files
Unzip downloaded file in a temporary location (e.g. *C:\Temp*). 

# Load installer
1. Open an Ensemble Terminal session
2. In the Terminal session change to your namespace (e.g. ENSEMBLE) and load the installer.
```
USER>zn "ENSEMBLE"
 
ENSEMBLE>do $system.OBJ.Load("C:\Temp\ITB-master\cache\cls\ITB\Installer.xml","c")
 
Load started on 01/04/2016 15:23:08
Loading file C:\Temp\ITB-master\cache\cls\ITB\Installer.xml as xml
Imported class: ITB.Installer
Compiling class ITB.Installer
Compiling routine ITB.Installer.1
Load finished successfully.
```
# Run installer
Call the Run method of the installer from the Terminal session specifying the temporary directory where installation files were unzipped.

```
ENSEMBLE>do ##class(ITB.Installer).Run("C:\Temp\ITB-master\cache")
```