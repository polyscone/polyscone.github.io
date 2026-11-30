+++
title = "Bug Fixes and Relaxation Flags"
description = "I add a Relax flag so the assembler can mark operands for later relaxation, then fix two x86-64 encoding bugs. I use NASM listings to check the displacement for a RIP-relative VADDPS and the REX prefix for MOVSX with SPL as the source register."
date = "2026-12-11"
duration = 1663
weight = 95
youtube_id = "LB1mhKyC1TI"
collection = "compiler_toolchain"

[[chapters]]
title = "Why Mark Operands for Relaxation?"
time = "00:00:00"
start = 0

[[chapters]]
title = "Choosing Where to Track Relaxation Candidates"
time = "00:02:05"
start = 125

[[chapters]]
title = "Adding the Relax Flag and Operand Method"
time = "00:03:33"
start = 213

[[chapters]]
title = "Clearing RegLo When Converting a Register to Memory"
time = "00:05:04"
start = 304

[[chapters]]
title = "Protecting Fixup IDs from Displacement Writes"
time = "00:07:11"
start = 431

[[chapters]]
title = "Adding the FixupID Accessor"
time = "00:09:09"
start = 549

[[chapters]]
title = "Finding Missing Coverage for MOVSX"
time = "00:11:38"
start = 698

[[chapters]]
title = "Adding a MOVSX Test with SPL"
time = "00:12:44"
start = 764

[[chapters]]
title = "Constructing the RIP-Relative EVEX VADDPS Test"
time = "00:13:32"
start = 812

[[chapters]]
title = "Comparing NASM and Encoder Output"
time = "00:15:18"
start = 918

[[chapters]]
title = "Tracing the Incorrect ModRM Byte"
time = "00:16:52"
start = 1012

[[chapters]]
title = "Moving the RIP-Relative Check Before Displacement Selection"
time = "00:20:48"
start = 1248

[[chapters]]
title = "Why MOVSX with SPL Needs a REX Prefix"
time = "00:21:21"
start = 1281

[[chapters]]
title = "Checking the MOVSX Operand Form"
time = "00:24:21"
start = 1461

[[chapters]]
title = "Selecting REX from RM8 and RegLo"
time = "00:26:12"
start = 1572

[[chapters]]
title = "Future Fixup Support for TLS and Global Offset Tables"
time = "00:26:56"
start = 1616
+++

I add a Relax flag so the assembler can mark operands for later relaxation, then fix two x86-64 encoding bugs. I use NASM listings to check the displacement for a RIP-relative VADDPS and the REX prefix for MOVSX with SPL as the source register.
