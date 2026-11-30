+++
title = "Encoder API Changes"
description = "I update the encoder API so the encoder owns its instruction slice and can emit into a caller-provided byte slice. I add an instruction append method and a separate emission method for instructions that should be encoded immediately, such as the NOPs used by ALIGN. I then update the example code and tests for the new API, fix references to the shared object fixup types, and run the tests, benchmarks and build. The benchmark is slower than before after the recent additions, and the changes prepare the API for optional relaxation passes in the assembler."
date = "2026-11-30"
duration = 620
weight = 89
youtube_id = "53Q-iN5fiGA"
collection = "compiler_toolchain"

[[chapters]]
title = "Reviewing the Existing Encoder API"
time = "00:00:00"
start = 0

[[chapters]]
title = "Making the Encoder Own Its Instructions"
time = "00:01:41"
start = 101

[[chapters]]
title = "Adding an Instruction Append Method"
time = "00:03:45"
start = 225

[[chapters]]
title = "Separating Direct Instruction Emission"
time = "00:04:15"
start = 255

[[chapters]]
title = "Updating the Example Code"
time = "00:05:08"
start = 308

[[chapters]]
title = "Updating the Encoder Tests"
time = "00:06:26"
start = 386

[[chapters]]
title = "Fixing Remaining Test References"
time = "00:08:48"
start = 528

[[chapters]]
title = "Running Benchmarks and Building"
time = "00:09:47"
start = 587

[[chapters]]
title = "Wrapping Up the API Changes"
time = "00:10:00"
start = 600
+++

I update the encoder API so the encoder owns its instruction slice and can emit into a caller-provided byte slice. I add an instruction append method and a separate emission method for instructions that should be encoded immediately, such as the NOPs used by ALIGN. I then update the example code and tests for the new API, fix references to the shared object fixup types, and run the tests, benchmarks and build. The benchmark is slower than before after the recent additions, and the changes prepare the API for optional relaxation passes in the assembler.
