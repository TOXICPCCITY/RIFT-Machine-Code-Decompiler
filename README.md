# RIFT

### Machine Code Decompiler & Binary Reconstruction Toolkit

RIFT is a reverse-engineering and decompilation project designed to reconstruct readable, high-level source-like code from compiled applications and binaries.

The objective is simple: take compiled machine code, analyze its structure and instructions, and reconstruct as much of the original program logic as possible.

RIFT does not claim to recover the exact original source code. Instead, it attempts to produce a meaningful reconstruction of the program, including its functions, control flow, expressions, variables, and other identifiable structures.

---

## Overview

Traditional disassemblers translate machine instructions into assembly language. RIFT aims to go further.

Rather than stopping at assembly output, RIFT analyzes the relationships between instructions and attempts to reconstruct higher-level programming structures.

The intended result is readable pseudocode that resembles the logic of the original application.

### Core objectives

- Decompile compiled binaries into readable pseudocode.
- Reconstruct functions and their relationships.
- Identify conditional branches and loops.
- Analyze control flow and data flow.
- Recover approximate variable types.
- Identify function calls and references.
- Preserve useful information from the original binary.
- Provide assembly and pseudocode views for comparison.

---

## Features

### Binary Analysis
Load and inspect compiled executable files and analyze their internal structure.

### Instruction Decoding
Translate machine instructions into understandable assembly representations.

### Function Reconstruction
Identify function boundaries, analyze instructions within functions, and reconstruct their approximate logic.

### Control-Flow Analysis
Recognize branches, conditional execution, loops, and function relationships.

### Type Recovery
Attempt to infer variable types, pointers, structures, and function signatures from available binary information.

### Pseudocode Generation
Convert analyzed instructions into higher-level, source-like representations.

### Binary Identification
Generate SHA-256 hashes to identify input files and verify binary integrity.

---

## Supported Formats

Planned input support:

| Format | Purpose |
|---|---|
| PE | Windows executables and libraries |
| ELF | Linux executables and shared libraries |
| Raw Binary | Unstructured machine-code input |

Architecture support is intended to expand independently of the file-format loader.

Initial architecture targets:

- x86
- x86-64

---

## Decompilation Pipeline

RIFT is designed around a modular analysis pipeline:

```text
       Compiled Application
                |
                v
          Binary Loader
                |
                v
        Instruction Decoder
                |
                v
         Function Analysis
                |
                v
       Control-Flow Analysis
                |
                v
         Data-Flow Analysis
                |
                v
           Type Recovery
                |
                v
       High-Level Reconstruction
                |
                v
          Pseudocode Output
```

Each stage contributes information to the reconstruction process.

---

## Important Limitations

Reconstructing original source code from compiled machine code is inherently difficult.

Compilation can remove variable names, comments, formatting, and other information that existed in the original source.

Optimization can also transform the original code significantly.

As a result:

- Original variable names may not be recoverable.
- Comments and formatting cannot generally be reconstructed.
- Original source-level structures may differ from reconstructed output.
- Some types and function signatures may remain uncertain.
- Optimized binaries can be particularly difficult to reconstruct accurately.

RIFT aims to recover program logic and structure, not guarantee byte-for-byte or textually identical original source code.

---

## Project Goals

RIFT is intended to become a modular, extensible, and reliable binary reconstruction toolkit.

Development priorities include:

1. Accurate instruction decoding.
2. Reliable function identification.
3. Improved control-flow reconstruction.
4. Better data-flow analysis.
5. More accurate type inference.
6. Readable pseudocode generation.
7. Support for additional architectures and executable formats.
8. Efficient analysis of large binaries.

---

## Integrity & Identification

RIFT can use SHA-256 to generate a cryptographic fingerprint of an input binary.

This helps identify analyzed files, detect changes, and associate analysis results with their original input.

SHA-256 is used for identification and integrity verification, not encryption.

---

## Disclaimer

RIFT is intended for legitimate software development, debugging, interoperability research, education, and authorized reverse engineering.

Users are responsible for ensuring that their analysis activities comply with applicable laws, licenses, and permissions.

---

## Project Status

**Development:** In Progress

RIFT is an evolving project. Features, supported architectures, binary formats, and reconstruction capabilities may change as development progresses.

---

**RIFT — Reconstructing the logic behind compiled code.**
