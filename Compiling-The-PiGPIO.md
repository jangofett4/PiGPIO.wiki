Firsly you want to grab the latest PiGPIO:
```sh
$ git clone https://github.com/jangofett4/PiGPIO
$ cd PiGPIO
```
Then you want to compile it with mono:
```sh
$ mcs -target:library -out:PiGPIO.dll -optimize+ PiGPIO.cs
```
Done! Now you are ready to use the PiGPIO.

### Note
You might also want to use this library included in your program (in other words, without compiling). This is discussed another page, "Using PiPGIO"