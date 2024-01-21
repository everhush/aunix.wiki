Your write-up is engaging and conveys your journey and motivation effectively. However, if you're looking for suggestions, here's a refined version for improved flow and clarity:

---

# Why Does This Exist?

Why not?

## Motivation

In the year 2020, 

the distro hopping saga began

a continuous switch between distributions in pursuit of the perfect system (a seemingly futile endeavor). 

This process was quite cumbersome, 
- mostly steps became repetitive
- especially since most live ISOs didn't support my wireless card (moral of the story: never get a Broadcom card).

Here are my opinions:

- Knowledge of installing a system isn't necessarily needed for using it (you can learn after getting a working system).
  - Maintaining the distro post-installation provides more valuable knowledge.
- While installing a system through the terminal might be an achievement initially, it often becomes a time-wasting routine.
- To learn how to build a bootable system from scratch (the usefulness of which is uncertain), consider going directly for [LFS](https://www.linuxfromscratch.org/). Bootstrapping distributions with a package manager barely teaches anything beyond using that package manager itself.

So, I decided to create this.

At that time, I was very new to Linux, making distro hopping easier for me.

- Now, I could use any GNU/Linux live image or already installed distribution to install any other distribution. This was particularly useful since my Broadcom wireless card only worked with a few live images, like [Antix](https://antixlinux.com/).

I aimed for simplicity so that users can easily understand how it works. Flexibility came along the way.

This might be wrong, but I believe `awk` is the only complex part of the script.

I set some limitations for myself:

- No predefined conditional statements, only conditional operators (no loops have been used yet, but will be if necessary).
- Use only a limited number of commands and dependencies, sticking to the absolute necessities.

This approach helped improve my thinking skills (or maybe not).

There were situations where I considered breaking those limits, but I always found a way around.

## Limitations

However, I've only stuck with two distributions for more than a day:

1. Artix: my first Linux distribution, and dinit suited me the best among many init systems I tried.
2. [NixOS](https://codeberg.org/XADE/dotbin/wiki/NixOS)

You can get a glimpse of my setup [here](https://codeberg.org/XADE/dotbin/wiki).

## Conclusion

I've learned a lot during this journey, and I'm still learning.

> Congrats, you have successfully wasted your time.

Regards,

**XADE**

--- 

Feel free to adjust it according to your preferences!