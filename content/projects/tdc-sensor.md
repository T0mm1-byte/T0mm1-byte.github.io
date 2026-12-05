---
title: CPA attack on hardware AES using a TDC sensor
summary: Building a TDC sensor on an FPGA to measure the power consumption of my own AES core and recover its key with a side-channel attack.
date: '2026-12-05'
series: tdc-sensor
language: SystemVerilog
requires: Digilent Cmod A7-35T, USB serial adapter, Vivado
status: In progress
repo: https://github.com/T0mm1-byte/TDC-Sensor_for_SCA_on_custom_AES_on_FPGA
---

Some months ago I implemented by hand AES-128 with a (vulnerable) custom mode of operation for my challenge [Eureka!](/challenges/eureka/). After that I began to wonder whether a correct implementation of my AES (that means without the mode of operation) could still be vulnerable to a Side Channel Attack.

AES on hardware is always a bit trickier than its software counterpart to be attacked since it isn't standardized and the leakage model must be decided looking at its implementation. The real problem for me was to not have an oscilloscope or an H-probe to measure the power consumed. How could I get voltage samples without these tools?

Fortunately I found this [paper](https://past.date-conference.com/proceedings-archive/2018/pdf/0393.pdf) about a hardware trojan that can do indirect voltage measurements sharing just the clock line with the target AES modules.

This sensor is called TDC, Time-to-Digital Converter, and it works this way: when a new value is put on the bus, for example after the first AES round, the bits must change from the plaintext ones to the state_1's. The more bits have to change, the more power is required (Hamming Distance). More power required means more transistors must change their state and so there are more capacitances to charge/discharge. The TDC sensor is made of a series of LUTs to create a delay and then a chain of transparent latches that can, and will, be sampled. The input of this structure is the clock. After choosing an arbitrary length for the chain of latches, for example 128, the number of LUTs must be decided in a way to have on average the falling edge of the clock at half the latches. The more capacitances there are to charge/discharge, the more delay the clock will have in the chain and the shorter its negedge will be in the latches chain. The result is a thermometric value for each cycle that's correlated with power usage.

In this work (I don't know how many parts it will take) I'll try to implement a TDC sensor to recover the key from my FPGA. I will document my progress and my errors during this journey.

My experiment setup is made of a Cmod A7-35T and a USB serial adapter. To program the FPGA I use Vivado.

<img src="/images/tdc-sensor/setup.jpg" alt="A Digilent Cmod A7-35T board wired to a red USB serial adapter with jumper wires" width="1600" height="1201" loading="lazy">
