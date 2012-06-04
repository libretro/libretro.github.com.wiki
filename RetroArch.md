# Welcome to Retro Arch

![libretro logo](http://i.imgur.com/xlGNy.png)

## What is Retro Arch?

RetroArch is a modular multi-system emulator system that is designed to  be fast, lightweight and portable.
It has features few other emulator  frontends have, such as real-time rewinding and game-aware shading.

## What is Libretro?

Libretro is the API that RetroArch uses. It makes it easy to port games 
and emulators to a single core backend, such as RetroArch.

For the user, this means - more ports to play with, more crossplatform 
portability, less headaches for developers having to reinvent the wheel 
writing boilerplate UI/port code - instead, they can get busy writing 
the emulator/porting the emulator/game.

## What platforms does it support?

We set the standard on cross-platform portability right now.

* Linux (x86 and x86_64)
* Windows (32bit / 64bit)
* MacOSX (PPC / Intel)
* PlayStation3
* Xbox 360 (XeXDK / Libxenon)
* Wii

## Why is it special?

Right now it's unique in that it runs the same emulator cores on 
multiple systems (such as Xbox 360, PS3, PC, Wii, etc). 

For each emulator 'core', RetroArch makes use of a library API that we 
like to call 'libretro'.

Think of libretro as an interface for emulator and game ports. You can 
make a libretro port once and expect the same code to run on all the 
platforms that RetroArch supports. It's designed with simplicity and 
ease of use in mind so that the porter can worry about the port at hand 
instead of having to wrestle with an obfuscatory API.

The purpose of the project is to help ease the work of the emulator/game 
porter by giving him an API that allows him to target multiple platforms 
at once without having to redo any code. He doesn't have to worry about 
writing input/video/audio drivers - all of that is supplied to him by 
RetroArch. All he has to do is to have the emulator port hook into the 
libretro API and that's it - we take care of the rest.