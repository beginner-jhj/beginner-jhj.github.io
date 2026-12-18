+++
date = '2026-12-16T13:09:16+09:00'
draft = false
title = 'Flash Memory Is'
+++

# Introduction

**Flash memory** is a non-volatile computer memory that can be erased or programmed electronically.

There are two main types of flash memory: **NAND** and **NOR**.

This post will discuss

- [How a flash memory works](#how-a-flash-memory-works).

- [Differences between NAND and NOR](#differences-between-nand-and-nor).

- [Where the two flash types are used](#where-the-two-flash-types-are-used)

## How a flash memory works

![Flash Memory Cell](/flash_memory_cell.png)

A flash memory consists of lots of cells and the above image describes a single cell of a flash memory. 

You can see many parts: control gate, IPD, floating gate etc.
I will briefly explain each part.

- **Control Gate**: It allows the floating gate to be erased or programmed electronically. 
It gets a positive voltage to pull electrons (program) from the channel that gets 0V, the opposite happens during erase to extract the electrons.

- **Inter-Poly Dielectric**: It's an insulating wall that makes electrons not able to escape from the floating gate. Its structure is O-N-O so that it can deliver a voltage to the floating gate while blocking the electrons.

- **Floating Gate**: It stores electrons. It's enclosed with insulating layers and not connected to any wires, which makes it floating; and also non-volatile feature comes from this structure.

- **Tunnel oxide**: This is also an insulating layer that keeps electrons inside the floating gate. It's the main door that electrons must pass. This layer cannot be overcome at usual energy, but can be tunneled when a high voltage is applied that makes its energy barrier thin enough to be passed. Tunnel oxide gets damaged whenever program and erase are run, which determines the lifespan of the flash memory.

- **Source Line**: This is a line connected to source area. This is a departure where electrons come from. This is usually 0V to make electrons flow from here to higher voltage (drain area). One source line is shared by multiple cells horizontally. 

- **Bit Line**: This is a line connected to drain area. This is a destination where electrons arrive. This is usually positive voltage to attract electrons. Bit line is connected to a sense amplifier that detects whether current flows or not. If the floating gate traps electrons, current doesn't flow and sense amp outputs 0, otherwise outputs 1. One bit line is shared by multiple cells vertically.

Okay, this is a cell. The key principle is storing electrons in a floating gate that is enclosed with insulators.

Those cells are arranged in a grid like below.

![Memory Cell Grid](/flash_cells_grid.png)

(BL: Bit Line, SL: Source Line, WL: Word Line)

**Word Line** is a new concept. This is a line that connects all control gates that are in the same row. We select cells by applying voltage to a specific word line (e.g: WL1). The control gate gets voltage from this line. 

This structure decides how program, read and erase operations work on a flash memory. However, NAND and NOR structures are a little different. So I want to explain them in the next section.

## Differences between NAND and NOR

The key difference is how cells are connected to a bit line. 

NAND cells that are in the same column are connected to a bit line in **series**. This allows NAND memory to have great capacity and low cost. But it prevents it from accessing a single cell directly. Cells can only be programmed and read within a group called PAGE. 

(PAGE is a name of a group of cells that share the same word line horizontally.)

On the other hand, NOR cells that are in the same column are connected to a bit line in **parallel**. This allows NOR memory to access a single cell directly and randomly. Cells can be programmed and read individually. But it also makes a NOR memory have lower density and higher cost.

Different structures make different pros and cons.

**NAND** must run an operation for a number of cells that makes its write fast. But as it cannot access a cell directly, its read operation is slow.

**NOR** can run an operation for a single cell that makes its read fast. And also NOR can read data at byte level, which allows CPU to execute code in-place. But as it costs really high power to write, it can program only few cells, which makes it slow.

While program and read are different, the way erase works is similar.
(But the speed of erase is much faster in NAND than NOR.)

The cells that are in a group of multiple rows and columns are called BLOCK in NAND and SECTOR in NOR. Both BLOCK and SECTOR are on one separately doped region inside the substrate, called **well**. By applying high voltage to the well, we can remove data from cells. And because of it, both NAND and NOR cannot erase a single cell, they must erase cells in units of a BLOCK or a SECTOR.

## Where the two flash types are used

As you can see above, NAND and NOR structures and features are quite different. And the usage is also different.

**NAND** that provides **vast capacity**, **low cost** and **fast write/erase** is used in:
- SSD
- Smartphone Storage
- SD Card, USB
- Data Center

Those places are likely to write and erase often and require lots of storage.

**NOR** that provides **direct and random access** and **fast read** is used in:
- Microcontrollers
- PC BIOS/UEFI
- Router
- Electronic Control Unit in automobiles.

Those places are likely to do **XIP (eXecute In Place)** and need **higher reliability**.

### References

[https://www.iue.tuwien.ac.at/phd/windbacher/node14.html](https://www.iue.tuwien.ac.at/phd/windbacher/node14.html)

[https://nexusindustrialmemory.com/guides/what-is-nand-memory/](https://nexusindustrialmemory.com/guides/what-is-nand-memory/)

[https://www.coresecurity.com/core-labs/articles/linux-flash-newbies-flash-memory-basics](https://www.coresecurity.com/core-labs/articles/linux-flash-newbies-flash-memory-basics)

*I wrote this post because I needed to understand flash memory to implement builtin esp32 IO ops that is used in Livero.
Now I became able to comprehend the physical features and principles of a flash memory, differences between two memory types and where they are used. I believe that this will help me write more stable and optimized code based on fundamental knowledge. Thank you.*
