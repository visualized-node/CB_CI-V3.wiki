# Usage Page
This page documents undocumented or documented methods, modules that are part of CB_CI

## Logger
Logger is the output handle of CB_CI
It can print out something in various different ways while also providing functions to output Errors from the errorhandler (**Flag.lua**)

### Nomenclature
- (W) Standard Text, Log, Filenamed print
- (E) Error
- (A) Attention Grabbing, Warning
### Log and LogW
Log(...) and LogW(filename, ...) are very similar functions that both print out something to the output. Altough the arguments may seem a little concerning to new scripters, "..." is a way to track arguments that we do not define, that are defined by the user and that have a variable amount of arguments (3, 8, infinite if it was a thing)

The difference between Log and LogW is that Log directly prints all the arguments without any prefix or filename printing whilst LogW prints something in the format: filename (W) arguments.

### Warn, WarnW, Exc, ExcW
These functions use different outputting functions but the concept is the same as Log and LogW
### [f]Flag
Outputs a flag, [f] is either Log, Warn, Exc