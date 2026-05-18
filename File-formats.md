*[Home](Home) > File formats*
# File formats
The following file formats are supported:

- **Agilent** (FTIR)
	- Single FTIR images (myfile.seq files) using `ChiAgilentFile`
	- Mosaicked FTIR images (myfile.dms files) using `ChiAgilentFile`    
- **Biotof** (ToFSIMS)
	- Spectral files (myfile.dat files) using `ChiBiotofFile`
	- Retrospective image files (myfile.xyt files) using `ChiBiotofFile`
- **Bruker** (FTIR)
	- Opus files (myfile.? files where ? is a digit. eg. myfile.0) using `ChiOpusFile` or `ChiBrukerFile`
	- Multiple spectra exported as a myfile.mat file using `ChiBrukerFile`
- **Ionoptika** (ToFSIMS)
	- Retrospective image files exported in the myfile.h5 format using `ChiIonoptikaFile`
- **Mettler Toledo** (FTIR)
	- Spectra exported to ASCII (myfile.asc) files using `ChiMettlerToledoFile`
- **PerkinElmer** (FTIR)
	- Spectral files (myfile.sp files) using `ChiPerkinElmerFile`
	- Retrospective image files (myfile.fsm files) using `ChiPerkinElmerFile`
- **Renishaw** (Raman)
	- WiRE Version 4 (myfile.wdf files), single spectra, multiple spectra, images using `ChiRenishawFile`
- **Thermo Fisher Scientific** GRAMS SPC (Generic)
	- Data stored in myfile.spc files using `ChiThermoFile`
- **Waters** (DESI)  
	- Retrospective image files (myfile.txt files) of centroided/peak detected data, via the text file that lives in the imaging subfolder of the DESI file's folder, using `ChiWatersFile`

*Note: Single files (sometimes multiple files at once) can be read using `ChiFile`. This works out the file format automatically. See [Example 6](Examples) for more information.*