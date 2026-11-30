+++
title = "Manually Resolving Fixups"
description = "I resolve same-section fixups in the assembler so local branches can use short displacements and the linker has fewer relocations to process. I check the generated ELF object with readelf and objdump, then add checks for zero sections and alignment in the COFF and ELF writers."
date = "2026-12-09"
duration = 1747
weight = 94
youtube_id = "n07CF-m1PmE"
collection = "compiler_toolchain"

[[chapters]]
title = "Why Resolve Fixups in the Assembler?"
time = "00:00:00"
start = 0

[[chapters]]
title = "Checking Whether Diff32 Symbols Share a Section"
time = "00:01:38"
start = 98

[[chapters]]
title = "Checking the Base Section Before Emitting a Relocation"
time = "00:04:50"
start = 290

[[chapters]]
title = "Applying the Diff32 Checks to COFF"
time = "00:06:35"
start = 395

[[chapters]]
title = "Resolving Local Branches and RIP-Relative References"
time = "00:07:22"
start = 442

[[chapters]]
title = "Implementing ResolveFixup and Calculating the Displacement"
time = "00:10:24"
start = 624

[[chapters]]
title = "Range-Checking and Writing One- and Four-Byte Displacements"
time = "00:12:48"
start = 768

[[chapters]]
title = "Testing Short and 32-Bit Jumps to a Local Label"
time = "00:15:15"
start = 915

[[chapters]]
title = "Inspecting Relocations and Jump Targets with readelf and objdump"
time = "00:16:08"
start = 968

[[chapters]]
title = "Adding AddZeroed and Rejecting Data and Fixups in Zero Sections"
time = "00:18:47"
start = 1127

[[chapters]]
title = "Simplifying AddFixup and Reordering AddAddress Parameters"
time = "00:21:07"
start = 1267

[[chapters]]
title = "Validating COFF and ELF Section Alignment"
time = "00:22:44"
start = 1364

[[chapters]]
title = "Rejecting the Zero Attribute on Text Sections"
time = "00:26:02"
start = 1562

[[chapters]]
title = "Updating Alignment After Emit and Fixing the COFF Read Flag"
time = "00:26:42"
start = 1602
+++

I resolve same-section fixups in the assembler so local branches can use short displacements and the linker has fewer relocations to process. I check the generated ELF object with readelf and objdump, then add checks for zero sections and alignment in the COFF and ELF writers.
