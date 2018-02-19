# Hardware

Lots of memory and an NVidia GPU supporting CUDA are required.

# Installation Guides

Theano Windows installation docs here
http://deeplearning.net/software/theano/install_windows.html

However, recommend this very helpful installation walkthrough (a few years old but still relevant)
https://www.codeproject.com/Articles/1158306/Theano-Machine-Learning-on-a-GPU-on-Windows

Kudos to Mr. Dino Konstantopoulos!

# Tricky Bits

CUDA toolchain for Visual Studio only supports specific versions of the Platform Toolset.

It was neccessary to change the (project) -> Properties -> General -> Platform Toolset to Visual Studio 2015 (v140)

That change is needed to allow building the CUDA sample apps (as suggested in Mr. Konstantopoulos blog).
