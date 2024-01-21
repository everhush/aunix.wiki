# Why Does This Even Exist?

Cuz why not?

## Motivation

Year 2020, 

The distro hopping begins,

continuously switching distributions in search of the perfect system (yeah, stupid). 

It was quite cumbersome, as most live isos didn't support my wireless card [moral of the story: never get a Broadcom card]. 

The steps were also very repetitive, such as partitioning and other tasks.


Here are my opinions:

* Knowledge of installing a system is not really needed for using it. (One can always learn after getting a working system.)
  * Maintaining the distro after installation will provide better knowledge, which will be more useful.
* While installing a system through the terminal might be an achievement for the first time, afterward, it's often just a waste of time.
* To learn how to build a bootable system from scratch (the usefulness of which is uncertain), consider going directly for [LFS](https://www.linuxfromscratch.org/). Bootstrapping distributions with a package manager barely teaches anything else than using that package manager itself.

So, I decided to create this.

At that time, I was very new to Linux, so this made distro hopping easier for me.

* As now, I could use any GNU/Linux Live image or already installed distribution to install any other distribution, which is nice because my Broadcom wireless card only worked with a few Live images, like [Antix](https://antixlinux.com/).

I aimed for simplicity, so that users can easily understand how it works. Flexibility came along the way.

This might be wrong, but I guess `awk` is the only complex part of the script.

I decided to keep some limitations for myself:

* No predefined conditional statements, but conditional operators. (Also, no loops have been used yet, but will be if necessary.)
* Use only a limited amount of commands and dependencies, which are the absolute necessity.

This helped me improve my thinking skills (alright, maybe not).

There were certain situations where I thought it was time to break those limits, but sooner or later found a way around.

## Limitations

However, I have only stuck with two distributions for more than a day:

1. Artix: my 1st Linux distribution and dinit suited me the best of many init systems I have tried.
2. [NixOS](https://codeberg.org/XADE/dotbin/wiki/NixOS)

One can get a glimpse of my setup [here](https://codeberg.org/XADE/dotbin/wiki).

## Conclusion

I have learned a lot during this journey, and I am still learning.

> Congrats, you have successfully wasted your time.

Regards,

**XADE**
