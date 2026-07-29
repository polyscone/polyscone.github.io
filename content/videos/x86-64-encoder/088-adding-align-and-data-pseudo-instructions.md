+++
title = "Adding ALIGN and DATA Pseudo-Instructions"
description = "I sketch how the assembler and higher-level compiler tools could share an in-memory module before writing ELF or COFF objects. Back in the x86_64 encoder, I fix missing REX prefixes for registers encoded in the opcode, move labels and fixups into the object package, and reject duplicate label declarations. I add ALIGN to pad the instruction stream with Intel's recommended multi-byte NOPs and DATA to embed raw bytes or reserve space for an address or the difference between two labels. After compiling the changes, I correct the alignment tracking, data fixup offsets and NOP selection in the padding loop."
date = "2026-11-26"
duration = 2824
weight = 88
youtube_id = "fIZVAI92nEM"
collection = "compiler_toolchain"

[[chapters]]
title = "Returning to the Encoder After Symbol Resolution"
time = "00:00:00"
start = 0

[[chapters]]
title = "Sketching the Assembler and Object Writer Pipeline"
time = "00:01:13"
start = 73

[[chapters]]
title = "Sharing an In-Memory Module with Higher-Level Tools"
time = "00:03:34"
start = 214

[[chapters]]
title = "Planning ALIGN, DATA and Jump Table Support"
time = "00:05:56"
start = 356

[[chapters]]
title = "Diagnosing Missing REX Prefixes for Opcode Registers"
time = "00:08:58"
start = 538

[[chapters]]
title = "Reproducing the Failures with NASM Test Cases"
time = "00:10:14"
start = 614

[[chapters]]
title = "Preserving Register Operands for REX Generation"
time = "00:11:41"
start = 701

[[chapters]]
title = "Renaming the Label and Fixup Helpers"
time = "00:13:38"
start = 818

[[chapters]]
title = "Sharing Label and Fixup Types in the Object Package"
time = "00:14:23"
start = 863

[[chapters]]
title = "Adding Addends and a Base Label for Differences"
time = "00:16:45"
start = 1005

[[chapters]]
title = "Capturing Displacements and Inferring Fixup Kinds"
time = "00:17:35"
start = 1055

[[chapters]]
title = "Rejecting Duplicate Label Declarations"
time = "00:20:54"
start = 1254

[[chapters]]
title = "Updating the Encoder Tests for the New Fixup API"
time = "00:23:41"
start = 1421

[[chapters]]
title = "Adding ALIGN and DATA Mnemonics and Operand Forms"
time = "00:24:26"
start = 1466

[[chapters]]
title = "Storing Raw Data and Tracking Section Alignment"
time = "00:26:16"
start = 1576

[[chapters]]
title = "Implementing the Bytes Operand Helper"
time = "00:27:51"
start = 1671

[[chapters]]
title = "Recording 64-Bit Address Fixups"
time = "00:28:43"
start = 1723

[[chapters]]
title = "Recording 32-Bit Differences Between Labels"
time = "00:31:40"
start = 1900

[[chapters]]
title = "Calculating Padding for ALIGN"
time = "00:32:55"
start = 1975

[[chapters]]
title = "Building a Table of Intel NOP Sequences"
time = "00:34:50"
start = 2090

[[chapters]]
title = "Emitting Multi-Byte NOPs to Reach the Boundary"
time = "00:37:55"
start = 2275

[[chapters]]
title = "Emitting DATA Bytes and Fixups"
time = "00:39:09"
start = 2349

[[chapters]]
title = "Reserving Space for Address and Difference Fixups"
time = "00:40:17"
start = 2417

[[chapters]]
title = "Compiling the Encoder and Sketching a Labelled Data Example"
time = "00:42:32"
start = 2552

[[chapters]]
title = "Considering a GOT Fixup Modifier"
time = "00:44:52"
start = 2692

[[chapters]]
title = "Tracking Maximum Alignment and Recording DATA Fixup Offsets"
time = "00:45:36"
start = 2736

[[chapters]]
title = "Fixing the NOP Selection from max to min"
time = "00:46:32"
start = 2792
+++

I sketch how the assembler and higher-level compiler tools could share an in-memory module before writing ELF or COFF objects. Back in the x86_64 encoder, I fix missing REX prefixes for registers encoded in the opcode, move labels and fixups into the object package, and reject duplicate label declarations. I add ALIGN to pad the instruction stream with Intel's recommended multi-byte NOPs and DATA to embed raw bytes or reserve space for an address or the difference between two labels. After compiling the changes, I correct the alignment tracking, data fixup offsets and NOP selection in the padding loop.
