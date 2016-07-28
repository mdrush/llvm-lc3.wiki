* Implement Asm Parser to allow for inline assembly
* Build clang with target triple
* Implement PC relative instructions
* Fold subtraction into constant, if possible, when expanding LC3::CMP
    * <http://llvm.org/docs/doxygen/html/MSP430ISelLowering_8cpp_source.html#l00810>
* Write some tests and show examples