Welcome to the prototypes_generator wiki!

Run `make` to generate executable.

To use it, run `./prototypes <file1> <file2> <file3> etc...`

It will create a file named `prototypes.txt` that will contain all of the prototypes of the functions written in your files organized in a nice way.
It is very useful to fastly generate properly organized include files when you have big projects

**WATCH OUT: **\n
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