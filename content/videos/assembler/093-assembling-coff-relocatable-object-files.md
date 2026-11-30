+++
title = "Assembling COFF Relocatable Object Files"
description = "I implement AssembleCOFF to write a relocatable COFF object from the same assembler module used by the ELF writer. I encode section alignment and permissions, map symbols to COFF storage classes, and write implicit relocation addends into the section data. I inspect the object with dumpbin, link it with libcmt.lib, and check the printed value and exit code."
date = "2026-12-07"
duration = 2104
weight = 93
youtube_id = "_ngaic35eko"
collection = "compiler_toolchain"

[[chapters]]
title = "Adapting the ELF Example for COFF"
time = "00:00:00"
start = 0

[[chapters]]
title = "Calling GetStdHandle and printf on Windows"
time = "00:01:15"
start = 75

[[chapters]]
title = "Passing the Module to AssembleCOFF"
time = "00:03:04"
start = 184

[[chapters]]
title = "Mapping Module Sections to COFF Sections"
time = "00:04:18"
start = 258

[[chapters]]
title = "Encoding Section Alignment with bits.Len"
time = "00:06:02"
start = 362

[[chapters]]
title = "Setting Section Contents and Memory Flags"
time = "00:09:49"
start = 589

[[chapters]]
title = "Mapping Symbols to COFF Types and Storage Classes"
time = "00:13:14"
start = 794

[[chapters]]
title = "Creating Symbols from Labels and Fixing the Symbol Map"
time = "00:17:00"
start = 1020

[[chapters]]
title = "Handling Implicit Addends at COFF Fixup Sites"
time = "00:19:03"
start = 1143

[[chapters]]
title = "Writing ADDR32 and ADDR64 Addends"
time = "00:21:20"
start = 1280

[[chapters]]
title = "Calculating the REL32 Addend for Diff32"
time = "00:23:13"
start = 1393

[[chapters]]
title = "Choosing REL32 Variants for Branches and RIP-Relative Memory"
time = "00:28:14"
start = 1694

[[chapters]]
title = "Fixing Type Conversions and COFF Package References"
time = "00:31:14"
start = 1874

[[chapters]]
title = "Inspecting testing.obj with dumpbin"
time = "00:33:52"
start = 2032

[[chapters]]
title = "Linking with libcmt.lib and Checking the Exit Code"
time = "00:34:25"
start = 2065
+++

I implement AssembleCOFF to write a relocatable COFF object from the same assembler module used by the ELF writer. I encode section alignment and permissions, map symbols to COFF storage classes, and write implicit relocation addends into the section data. I inspect the object with dumpbin, link it with libcmt.lib, and check the printed value and exit code.
