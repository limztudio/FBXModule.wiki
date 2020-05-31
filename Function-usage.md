**bool FBXCheckCompatibility(void)**
>summary:
>* this function will return true if any features of FBXModule is working on the processor.

>remarks:
>* if *_SIMD_AVX* is defined, the function will test if the machine supports AVX2 instructions.
>* if *_SIMD_FMA* is defined, the function will test if the machine supports FMA3 instructions.
>* note that FBXModule assumes SSE4 instructions are supported on the machine.

***

**unsigned long FBXGetErrorCount(void)**
>summary:
>* returns total error count.

***

**int FBXGetLastError(char\* szMessage)**
>summary:
>* returns last occurred error message and its length.

>remarks:
>* basically, this function pops error message from a stack when it called.  
>  but if *szMessage* is *null*, the function only returns the length of last error message without popping message.  
>  so you can assign your buffer by the length to contain the error message.  
>  then set *szMessage* to your buffer and call this function again. the message will be copied to your buffer.  
>  this mechanism is similar with *MultiByteToWideChar(...)* or *WideCharToMultiByte(...)* functions of WinAPI.  
>  but mind if the function return *0*, the stack will automatically pop the last message even if *szMessage* is *null*.  
>  also, if no error occurred or no more error remaining on the stack, the function will return *-1*.