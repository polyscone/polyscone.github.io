+++
title = "Assembling ELF Relocatable Object Files"
description = "I implement AssembleELF to turn an assembler module into a relocatable ELF object file. I map sections, symbols and labels to their ELF counterparts, then turn AMD64 fixups into relocations. I inspect the result with readelf and objdump before linking and running an example that calls printf and exit."
date = "2026-12-04"
duration = 1841
weight = 92
youtube_id = "7KZWkUotCg4"
collection = "compiler_toolchain"

[[chapters]]
title = "Planning AssembleELF"
time = "00:00:00"
start = 0

[[chapters]]
title = "Mapping Module Sections to ELF Sections"
time = "00:01:21"
start = 81

[[chapters]]
title = "Creating ELF Symbols and Setting Their Binding"
time = "00:04:17"
start = 257

[[chapters]]
title = "Defining Symbols from Section Labels"
time = "00:06:58"
start = 418

[[chapters]]
title = "Looking Up Fixup Targets and Clearing Relocation Sites"
time = "00:10:08"
start = 608

[[chapters]]
title = "Building Relocations and Adjusting Addends"
time = "00:13:28"
start = 808

[[chapters]]
title = "Choosing AMD64 Relocation Types"
time = "00:16:08"
start = 968

[[chapters]]
title = "Fixing Build Errors and Tracing a Duplicate Definition"
time = "00:20:37"
start = 1237

[[chapters]]
title = "Skipping Labels with Negative Offsets"
time = "00:23:49"
start = 1429

[[chapters]]
title = "Inspecting the Object with readelf and objdump"
time = "00:24:04"
start = 1444

[[chapters]]
title = "Linking and Running the printf Example"
time = "00:25:26"
start = 1526

[[chapters]]
title = "Deferring Local Fixup Resolution and Checking Relocation Sizes"
time = "00:27:46"
start = 1666
+++

I implement AssembleELF to turn an assembler module into a relocatable ELF object file. I map sections, symbols and labels to their ELF counterparts, then turn AMD64 fixups into relocations. I inspect the result with readelf and objdump before linking and running an example that calls printf and exit.
