<b>Sept 2015: The 'zsave' function</b>

We have introduced the function 'zsave' into the zoosystem. This function allows process information to be saved in the zoofile. For example, if the function 'bmech_normalize' was run to normalize data, the following field would be found in the zoo file: 'data.zoosystem.processing = 'bmech_normalize'. Additionally processes are appended to this section in the order they are implemented. This acts as a way to check exactly what analysis has been done on the raw data.   

The zsave function can be easily implemented into your custom processing files by replacing the save line, usually 'save(fl{i},'data') with 'zsave(fl{i},data)'. If you would like to include additional processing information, a third string argument can be added to zsave. For example, 'zsave(fl{i},data,'my details') called by the function 'bmech_myprocess' would lead to the field 'data.zoosystem.processing = 'bmech_myprocess my details'.

Please report any bugs to philippe dot dixon at gmail dot com

<b>July 2015; The zoosystem v1.2<b>

This update rolls out a number of significant changes to the zoosystem m-files and help files making it easier for users to get off the ground with the zoosystem on their own. Users are invited to explore the sample data, updated exercises, and power-point presentation.  

