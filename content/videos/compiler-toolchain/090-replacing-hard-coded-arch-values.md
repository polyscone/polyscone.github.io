+++
title = "Replacing Hard-Coded Arch Values"
description = "I add an architecture constant to the object package so the assembler can pass its target to the ELF and COFF writers."
date = "2026-12-01"
duration = 503
weight = 90
youtube_id = "F6g3fcz9JkM"
collection = "compiler_toolchain"

[[chapters]]
title = "Reviewing the ELF and COFF Writers"
time = "00:00:00"
start = 0

[[chapters]]
title = "Finding the Hard-Coded Machine Values"
time = "00:00:40"
start = 40

[[chapters]]
title = "Defining Arch in the Shared Object Package"
time = "00:01:47"
start = 107

[[chapters]]
title = "Passing the Architecture to WriteTo"
time = "00:02:20"
start = 140

[[chapters]]
title = "Selecting the ELF Machine Value"
time = "00:03:08"
start = 188

[[chapters]]
title = "Updating the Example Calls to WriteTo"
time = "00:04:03"
start = 243

[[chapters]]
title = "Limiting the Leading Null Byte to ELF String Tables"
time = "00:04:36"
start = 276

[[chapters]]
title = "Selecting the COFF Machine Value"
time = "00:06:14"
start = 374

[[chapters]]
title = "Running the COFF Example"
time = "00:07:02"
start = 422

[[chapters]]
title = "Sharing the Target Architecture with the Assembler"
time = "00:07:41"
start = 461
+++

I add an architecture constant to the object package so the assembler can pass its target to the ELF and COFF writers.
