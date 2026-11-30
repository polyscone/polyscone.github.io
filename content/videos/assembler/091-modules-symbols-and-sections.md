+++
title = "Modules, Symbols, and Sections"
description = "I build a higher-level assembler module to hold symbols and sections before writing an object file. I collect instruction bytes, labels and fixups from the x86 encoder, then add helpers for section alignment, strings and addresses. This sets up the next step of turning module symbols and fixups into ELF symbols and relocations."
date = "2026-12-02"
duration = 2431
weight = 91
youtube_id = "bueicPt9lV4"
collection = "compiler_toolchain"

[[chapters]]
title = "Reviewing the Object Writer Example"
time = "00:00:00"
start = 0

[[chapters]]
title = "Sketching the Assembler Module API"
time = "00:00:59"
start = 59

[[chapters]]
title = "Defining the Module, Symbol and Section Types"
time = "00:05:19"
start = 319

[[chapters]]
title = "Adding Symbols and Checking for Duplicate Names"
time = "00:08:06"
start = 486

[[chapters]]
title = "Creating Sections and Setting Their Alignment"
time = "00:12:03"
start = 723

[[chapters]]
title = "Adding Text Sections with a Typed Encoder"
time = "00:13:43"
start = 823

[[chapters]]
title = "Adding Strings and Data to Sections"
time = "00:15:39"
start = 939

[[chapters]]
title = "Sketching AssembleELF and Collecting Encoder Output"
time = "00:20:03"
start = 1203

[[chapters]]
title = "Aligning Sections and Padding Their Data"
time = "00:26:15"
start = 1575

[[chapters]]
title = "Recording Data Fixups and Label IDs"
time = "00:28:26"
start = 1706

[[chapters]]
title = "Adding Addresses That Refer to Other Symbols"
time = "00:34:30"
start = 2070

[[chapters]]
title = "Compiling the Module and Fixing Errors"
time = "00:38:52"
start = 2332
+++

I build a higher-level assembler module to hold symbols and sections before writing an object file. I collect instruction bytes, labels and fixups from the x86 encoder, then add helpers for section alignment, strings and addresses. This sets up the next step of turning module symbols and fixups into ELF symbols and relocations.
