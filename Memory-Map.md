Memory is divided into 256 byte pages, from $00xx to $FFxx.

**ZERO PAGE**
Is $00xx and is used by the CPU for very fast memory access.

**STACK**
Is $01xx

**USER MEMORY**
Is $02xx->heap

**HEAP**
Is user memory<-$F6xx

**VIDEO**
Is $F7xx - $FAxx
Mapped memory is from $F700 to $FACO
Cursor horizontal is at $FAFE
Cursor vertical is at $FAFF

**KERNAL**
Which is "nonvolatile" RAM, and goes from $FBxx-$FFxx.