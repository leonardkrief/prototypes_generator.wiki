Run `make` to generate executable.

To use it, run `./prototypes <file1> <file2> <file3> etc...`

It will create a nicely organized file named `prototypes.txt` that will contain all prototypes of your functions in your files.
It is very useful to fastly generate neat include files for big projects

       
     
   

     <br />
   <br />       


### WATCH OUT:
this program supposes that all your functions are written like that:
`type function(args...) 
{  
code... 
}`
If your functions have such structure for example, it won't work:
`type function(args...)
{ some code on this line  
code...  
}`

Do not hesitate to improve it must not be very difficult I believe.