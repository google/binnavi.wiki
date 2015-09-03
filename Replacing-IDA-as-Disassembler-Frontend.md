# Technical Requirements
1.  **Multiplatform**  
  it is beneficial to be able to handle multiple processors platforms or at least be designed in a way that adding a new platform is easy. You don't want to implement all the reconstruction logic again for each platorm again and again.
2. **Binary file parsers**  
  has parsers for known binary file formats (e.g. ELF, PE, Mach-O ...) but also accept binary blobs.
3. **Support instruction aliasing**  
  Being able to re-decode at an offset of an already decoded instruction to deal with x86 instructions and self modifying code. 
4. **Control flow reconstruction**  
  lots of issues here, that's why this should be expanded into an own chapter but for now a few points which mostly deal with the code vs. data problem:  
  - use debug information, symbols, recognize libraries, compilers, high level language through signatures and patterns
  - recursive traversal disassembling; perform a value analysis and follow the jumps
  - jump tables, switches, function pointer, vtables
  - use heuristics about addresses pointing into code etc. (there are many such simple heuristics that help a lot!)
  - manual hints by the user to instruct about jump targets, entry points, funtions, data etc.
  - use patterns to recognize compiler idioms to resolve hard cases
  - self modifying code, packers: this one is difficult :) but lots of knowledge out there how to partially solve this.
  - use a dynamic analysis to resolve targets that are difficult to find statically
        
  For each of the above problem and many more there exists already plenty of research and  solutions. Part of it has been implemented and part of it is only described in blogs, presentations or academic publications. Everything is thus spread all over the net and has to be collected and brought to use.
        One idea is to evaluate potential disassemblers on how they deal with above problems by having testcases for each problem. Later we could collect heuristics and research material on how to solve the problems and implement them.
    

# General Requirements
2. **License**  
  open source is definitely better than freeware or similar as disassemblers require constant love to be improved. Having the source code in the open simply scales better when fixing bugs.
3. **Implementation language**  
  programming language is not of much concern as long as it is interfaceable with Binnavi without causing too much headache. However, the easier the toolchain to build and ship this together with Binnavi on Linux, Win, Mac the better. Languages that run in the JVM have an obvious advantage.
4. **Undead**  
  Having a community or active developer(s) behind it or at least being easy to pick up development on it.


# Existing disassemblers
Below a non-comprehensive list of existing disassemblers that fit some of the above mentioned criteria.

- `Bindead` https://bitbucket.org/mihaila/bindead  
    Decodes x86, AVR to own IL (RREIL) and performs a static analysis (value analysis) of the code and CFG reconstruction.  
    *License*: GPLv3  
    *Implementation Language*: Java, alternative decoder frontend: SML compiled to C with many language bindings for the generated disassemblers
- `Jakstab` http://www.jakstab.org  
    Decodes x86 to own IL and performs a static analysis (value analysis) of the code and CFG reconstruction.  
    *License*: GPLv2  
    *Implementation Language*: Java
- `MC-Sema` https://github.com/trailofbits/mcsema  
    Decodes x86 to LLVM and performs CFG reconstruction (TODO: more details needed!).  
    *License*: BSD3  
    *Implementation Language*: C++
- `Radare2` http://www.radare.org  
    Decodes nearly every architecture out there. Performs CFG reconstruction (TODO: more details needed!). Has an IL (ESIL) to emulate instructions.  
    *License*: LGPL  
    *Implementation Language*: C with bindings for many other languages
- `BAP` https://github.com/BinaryAnalysisPlatform/bap  
    Decodes multiple architectures (TODO: more details needed!) to an IL (BIL) and performs static analysis (value analysis) on it and CFG reconstruction.  
    *License*: MIT  
    *Implementation Language*: OCaml with Python bindings and a JSON API
- `Insight` http://insight.labri.fr/trac  
    Decodes x86 to own IL and performs a static analysis (value analysis) of the code and CFG reconstruction.  
    *License*: BSD  
    *Implementation Language*: C++
- `diStorm3` http://ragestorm.net/distorm  
    Decodes x86. Performs a "basic control flow analysis" (TODO: more details needed!).  
    *License*: GPL  
    *Implementation Language*: C
- `Capstone` http://www.capstone-engine.org  
    Decodes nearly every architecture out there. No instruction semantics and no CFG reconstruction.  
    *License*: BSD  
    *Implementation Language*: C with bindings for nearly every language out there  
- `objdump` a.k.a `binutils`  https://sourceware.org/binutils/docs/binutils/objdump.html  
    Decodes many architectures but no control flow reconstruction.  
    Common wisdom (citation needed!) has it that `objdump` is quite buggy when decoding instructions. Many disassemblers in the last years tried to move away from `objdump` for that reason. However, it is still quite ubiquitous and its output format is often imitated.  
    *License*: GPL  
    *Implementation Language*: C

Write one from scratch if you don't like the existing ones ;) but you will be busy for a while. I might be nice to put these and some more into a table in the wiki and comment how they cope with some of above mentioned problems as I just put up a very brief summary for each. This will take some effort though is not the biggest priority for now but nice to have later on.

# Intermediate Languages
As can be seen above there are many intermediate languages (ILs) but I just want to point out the two classes of ILs:
- Intermediate language low level (ILL) - instructions representation
    this is either generic for each architecture or specific but it mostly is just a tree of objects for instruction address, mnemonic and operands
- Intermediate language high level (ILH) - instructions semantics
    this is more abstract than the above and captures all the effects on the processor and memory state for each instruction. Often one above ILL instruction is decomposed into N semantic instructions. See the REIL paper for why this is smart ;)

I also do not want to start debating which language and which approach is better as an intermediate language, that has been debated endlessly and does not help.
It should be just noted that we are working here on Binnavi which uses an instruction tree format (similar to IDA? unsure about that) for the ILL and uses REIL as the ILH.
They have translators for various architectures for ILL -> ILH (REIL) so that does not need to be implemented. Translators for the other way round do not exist imho. Hence if you want to interface your disassembler with Binnavi you should translate your IL to either their ILL or to REIL. That's now my next discussion point.


# Alternatives for interfacing a disassembler with Binnavi
So there are many disassemblers out there that solve the decoding and CFG reconstruction problem. Nevertheless, we still need to plug the existing disassemblers into Binnavi and that should be now the first step. Some ways how this can be achieved:

- write the disassembled native instructions to the Binnavi PostgreSQL database using their ILL instruction format
- produce Java instruction objects (ILL or REIL) and load that into Binnavi. Here one could reuse some of their code to write these objects back out to the database although that does not seem yet to be so easy to do, see #21 
- write out a text file with REIL instructions and use an assembler to get that into Binnavi as Java objects. Don't know if an assembler exists but REIL is just a handful of instructions so building one would not be difficult. One could also pass binary data as hex bytes in the text file but of course that is not very scalable for disassembling huge files. However, for the beginning it would be a simple interface. Here the same problem applies that one needs to write the REIL data back to the database. Another much bigger problem is that a translator from REIL to native instructions (ILL) does not exist so the database would not contain the native instructions when choosing this way.
- a hybrid approach. Use one of the CFG reconstructing disassemblers to produce a list of addresses for the native instructions. Then use a different disassembler (e.g. Capstone) to disassemble an instruction for each address and feed it into the Binnavi database. I mention this only for the case that someone would rather pick up the task to work on a Capstone to Binnavi db translation than for any of the other tools. However, this approach might suffer from mistakes as you use two different disassemblers to process the binary which might disagree on what they decode.