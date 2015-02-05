<h3>Frequently Asked Questions</h3>

<hr>

<strong>Q1.</strong> When I'm using VMWare (Fusion, Workstation) I cannot get the 3D visualizer to work. How do I fix that?

<strong>A1.</strong>Symptom: the simulation runs and the visualization window appears, but no objects are actually drawn. This appeared to be due to display drivers and/or non support of hardware-accelerated rendering.To address this, go to <i>Virtual Machine Settings</i>, and check the <i>Accelerate 3D Graphics</i> box under Display settings; now the simulations draw properly.
<hr>

<strong>Q2.</strong> I can't get my compiled Java classes to work in Drake (e.g. after running make)

<strong>A2.</strong> This could possibly be an issue with the version of the Java compiler (javac) installed on your system. MATLAB currently cannot run classes that have been compiled with the Java 1.7 (or free alternative compilers that are version 1.7 compliant). You should retarget your compiling for version 1.6. This can be done by passing javac the --source=1.6 --target=1.6 flags.
<hr>

<strong>Q3.</strong> Error building Drake w/ MATLAB R2013a after switching to Mavericks

Symptoms: when running make in drake, you get the following error messages:
xcodebuild: error: SDK "macosx10.7" cannot be located.
xcrun: error: unable to find utility "clang", not a developer tool or in PATH
-- compiler1 version string:
-- compiler2 version string: 4.2.1
CMake Error at cmake/mex.cmake:203 (message):
  Your cmake C compiler is: /usr/bin/cc but your mex options use: xcrun -sdk
  macosx10.7 clang .  Consider rerunning 'mex -setup' in Matlab.

<strong>A3.</strong> 
Cause: Matlab's mexopts.sh in the bin folder of your Matlab installation statically refers to the 10.7 sdk, which was removed in Mavericks . 

<a href="http://stackoverflow.com/questions/20294160/matlab-error-regarding-compile-mex-command"> Fix: Replace all occurrences of '10.7' in mexopts.sh by '10.9'. After this, run 'mex -setup' in Matlab and select the option that mentions mexopts.sh (option 1 in my case).</a>

<hr>
<strong>Q4.</strong> Can't compile mex after upgrading XCode to 5.1 on Mac.
   http://www.mathworks.com/matlabcentral/answers/121305-mex-cpp-under-matlab-2013b-and-xcode-5-0
   http://stackoverflow.com/questions/22367516/matlab-mex-compile-error

```
/Applications/MATLAB_R2012a.app/extern/include/tmwtypes.h:819:9: error: unknown type name 'char16_t'
typedef char16_t CHAR16_T;
```

<strong>A4.</strong> MATLAB's types are not compatible with the newest version of clang.  Hopefully they will get in sync soon, but for now I've decided the best fix is to edit the twmtypes.h file:

```
/*typedef char16_t CHAR16_T;*/
typedef UINT16_T CHAR16_T;
```

<hr>
<strong>Q5.</strong> Drake tells me I don't have Simulink 3D Animation Toolbox, but I'm sure that I do!

<strong>A5.</strong> You might have to actually tell MATLAB to install the tool, running `vrinstall` in MATLAB.  On windows, use `vrinstall -install editor`.

<hr>
<strong>Q6.</strong> Undefined symbol "___sincos_stret" on Mac.  

<strong>A6.</strong> This is an optization in the XCode 5.  Update your mexopts.sh to make sure your MACOSX_DEPLOYMENT_TARGET is set to 10.9.  (It's best to just search and replace 10.8 for 10.9)


<hr>
<strong>Q7.</strong> I'm having trouble trying to install drake on Ubuntu after installing NVidia drivers. I get the error:
```
make[5]: *** No rule to make target `/usr/lib/x86_64-linux-gnu/libGL.so', needed by `lib/libbot2-frames-renderers.so.1'.  Stop.
```

<strong>A7.</strong> You may need to follow these steps:
http://techtidings.blogspot.com/2012/01/problem-with-libglso-on-64-bit-ubuntu.html

<hr>
<strong>Q8.</strong> Can't find `jpeglib.h` when compiling bot2-vis on Mac.

<strong>A8.</strong> Make sure you've installed the xcode command line tools with `xcode-select --install`, then `rm bot2-vis/pod-build` and run `make` again.

<hr>
<strong>Q9.</strong> What is Drake's default coordinate system?

<strong>A9.</strong> X-forward, Y-left, Z-up: <br>
<img src="https://raw.githubusercontent.com/andybarry/drake/master/doc/drake-coordinate-system.png" align="left" height="300" width="541" >

