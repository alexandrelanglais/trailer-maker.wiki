# How to use

Run the following command: 
 >trailer-maker  -f &lt;input-file-path> -d &lt;duration-in-ms> -l &lt;cut-length-in-ms> -s &lt;start-time-in-ms> --preserve -o &lt;output-directory>

**What are the available options?**
 * -f: input file [required]
 * -d: duration in milliseconds of the generated trailer [required]
 * -l: cut length in millisecond of each parts of the trailer [required]
 * -o: output path
 * -s: start time in the original video in milliseconds
 * --preserve: preserve the original file name
 * --prepend-length: prepend the duration to the name of the generated trailer

**Example**
Generate a trailer from input file movie.avi into the folder /tmp with duration of 15 seconds and cut length of 2 seconds and preserve the original file name:
 >trailer-maker -f movie.avi -d 15000 -l 2000 -o /tmp --preserve

Generate a trailer from input file movie.avi into the folder /tmp with duration of 15 seconds and cut length of 2 seconds and start at 5 seconds from the beginning :
 >trailer-maker -f movie.avi -d 15000 -l 2000 -o /tmp --preserve -s 5000
 

