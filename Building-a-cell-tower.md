# How to Build a Cell Tower from Scratch

In this guide, we will see the hardware we need to get started, what software to use, and the process we went to for creating our first prototypes

Pre-requesities:
* Basic Knowledge about Linux
* Debugging skills

Goal: Set up your own cellular base station (and put it in a case!)

**Disclaimer**: Beamlink, Portable Cell Initiative, and its affiliates does not take responsibility for the actions of users reading this guide, wiki, or repository. Follow all local laws and requirements in your jurisdiction. We offer no warranty. Users use electronic and radio equipment at their own risk.

***

## Hardware Overview

The basic parts that we need to start off with:
1. A linux server - We will be using the [Odroid XU4](https://www.hardkernel.com/main/products/prdt_info.php), which is similar to the Raspberry Pi but has a 6x faster CPU, gigabit Ethernet, USB3.0 (very important), and support for what are called "eMMC modules", which store data but are much faster than traditional SD cards
2. A "Software-defined radio", or a radio that can be programmed with our linux server. Use the [BladeRF x40](https://www.nuand.com/blog/product/bladerf-x40), because it can use any of the frequencies you could ever want and works really well with the software packages we have chosen.
3. The power adapters for both things.
4. 