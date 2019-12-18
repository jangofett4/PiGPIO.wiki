## With Compiled Library
Lets write a basic program that uses PiGPIO, program.cs:
```cs
using System;
using PiGPIO;

namespace Program
{
    public static class Program
    {
        public static void Main(string[] args)
        {
            GPIO.Flush();
            GPIO.Export(17, PinMode.Output);
            GPIO.On(17);
            Console.ReadKey(true); // wait here
            GPIO.Unexport(17)
        }
    }
}
```
This program will close all open pins, re-open pin 17, write digital 1 to it and wait for user key press. After a key is pressed pin gets closed.  
Assuming you have done the previous chapter, compiling and running:
```sh
$ mcs -out:program -r:PiGPIO.dll program.cs
$ ./program

$
```

## With Source File
You might want to just use the source file itself, so there will be no 'dll' files around the executable and code might execute a little bit faster.  
Same code, compiling and running:
```
$ mcs -out:program PiPGIO.cs program.cs
$ ./program

$
```
This will create a single executable that contains both your program and PiGPIO