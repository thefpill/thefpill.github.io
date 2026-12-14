
---
layout: post
title: "Not so basic memory"
date: 2026-12-14 08:30
tags: [Windows Internals , MemoryForensics, Windows Kernel ]
---

We last left of at `HEAP Entries`  and how to acquire them but we are far from leaving the memory space of our running processes. 

We can think of the `HEAP` as the content layer and to better understand the context of what we are actually looking at we need some sort of a map - fortunately `MBI` ( `MEMORY_BASIC_INFORMATION` ) is just that - a structural map - that doesn't rly tell us what is inside but it helps us in understanding boundaries and permissions for continuous ranges of memory. 

 Getting the `MBI` is quite straight forward. We point [VirtualQueryEx](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualqueryex) at the base address of the region  with right permission handle - tell it where it can write the queried buffer - [MBI](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-memory_basic_information) and we are done right ? 
 
```
typedef struct _MEMORY_BASIC_INFORMATION {
  PVOID  BaseAddress;
  PVOID  AllocationBase;
  DWORD  AllocationProtect;
  WORD   PartitionId;
  SIZE_T RegionSize;
  DWORD  State;
  DWORD  Protect;
  DWORD  Type;
} MEMORY_BASIC_INFORMATION, *PMEMORY_BASIC_INFORMATION;
```

Well sort of.  We have a map and its up to us on how we use it.  
Typical process memory can be broken up to 3 different categories - [malicious memory artifacts](https://www.forrest-orr.net/post/malicious-memory-artifacts-part-i-dll-hollowing ) makes this distinctions quite clear 

- Private memory – not to be confused with memory that is un-shareable with other processes. All memory allocated via [NTDLL.DLL!NtAllocateVirtualMemory](https://href.li/?https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/ntifs/nf-ntifs-ntallocatevirtualmemory) falls into this category (this includes heap and stack memory).
    
- Mapped memory – mapped views of sections which may or may not be created from files on disk. This does not include PE files mapped from sections created with the **_SEC_IMAGE_** flag.
    
- Image memory – mapped views of sections created with the **_SEC_IMAGE_** flag from PE files on disk. This is distinct from mapped memory. Although image memory is technically a mapped view of a file on disk just as mapped memory may be, they are distinctively different categories of memory.

Couple of things I was somewhat confused by after reading this.
	Private memory – not to be confused with memory that is un-shareable with other processes

According to [MS Docs](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-memory_basic_information) the  

| **MEM_PRIVATE**0x20000 | Indicates that the memory pages within the region are private (that is, not shared by other processes). |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |

Means just that : the pages within region are not shared by other processes. So what gives ? This threw me for a loop, but lets clear it up ( to the best of my knowledge )

###  So how does memory sharing work ? 

In [this](https://ibraverse.ca/tech/windows-memory-management-deep-dive/) deep-dive we learn that `shared memory` can be defined as memory that is visible to more then one process, or that is present in more then one process virtual address space. 
The underlying primitives in the memory manager used to implement shared memory are called *file mapping objects*  or also known as -> `Section Objects` 

[Section objects](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/section-objects-and-views) provide not only a way for a process to share parts of its memory address space with other processes but also a mechanism by which process can map a file into its memory address space. Creating [file mapping](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-createfilemappinga) object does not actually map the `view` into a process address space.The [MapViewOfFile](https://learn.microsoft.com/en-us/windows/desktop/api/memoryapi/nf-memoryapi-mapviewoffile) and [MapViewOfFileEx](https://learn.microsoft.com/en-us/windows/desktop/api/memoryapi/nf-memoryapi-mapviewoffileex) functions map a view of a file - `view` of a section is a part of the `section` that actually visible to a process.

All memory sections are supported("backed") by disk files - when we create a section we are able to identify a specific data file to which the section will be backed. If no backing file was identified -> the section is backed by system's paging paging file ( the section is called a *page-file-backed* section )
___ 
So far we have learned that to have a `shared memory` we need `Section Object` with a mapped `view` that gives us a "window" ( depending on the permissions ) that enables the process to read or write to that mapping.   

However, we still haven't addressed how this relates to `private memory` but before we do that we have to go even deeper still. Lets talk kernel ! 

### VAD nodes 

I don't want to get into whole section about **Virtual Address Descriptors** (`VAD`s) - maybe we will tackle them in another post so I will just borrow a section from book : *Art of Memory Forensics* that introduces VAD 

*A process’ VAD tree describes the layout of its memory segments at a slightly higher level 
than the page tables. The operating system, not the CPU, defines and maintains these 
data structures. Thus, the OS can populate the VAD nodes with information about the 
underlying memory ranges that the CPU doesn’t necessarily care about. For example, 
VADs contain the names of memory-mapped files, the total number of pages in the region, 
the initial protection (read, write, execute), and several other flags that can tell you a lot 
about what type of data the regions contain.*

VAD tree sits at +`0x7d8` in `_EPROCESS` as the `VadRoot`

The `VadRoot` contains a pointer to the `_RTL_AVL_TREE` structure which acts as a wrapper structure for `_RTL_BALANCED_NODE` which in turn can then be used to transverse the rest of the tree.

 Each VAD node  has a set of pointers to its child nodes  and parent node  also  a `StartingVpn` and `EndingVpn`define the inclusive virtual page range belonging solely to that individual VAD node (not its left or right child subtrees) Just as side note  - `VPN`s are page numbers, not 
addresses. To get the address, you have to multiply the page number by the size of a page ( typically 4kB )

####  Allocation and traversal time ! 

When process calls for virtual memory - The `memory manager` executes different internal routines depending on the syscall - choosing the smallest pool structures that can hold the required metadata. 

Standard `NtAllocateVirtualMemory` / `VirtualAlloc` (`MEM_PRIVATE`) - gets assigned `_MMVAD_SHORT` that is `0x40`bytes 

`NtMapViewOfSection` / `MapViewOfFile` (`MEM_IMAGE` & `MEM_MAPPED`) - get regular full size `_MMVAD` that is `0x88` bytes 

On the other hand  the kernel at traversal time checks every node linked into a process's `VadRoot` tree  with the exact same `0x40` byte `_MMVAD_SHORT` and checks two bits inside `VadFlags` (`+0x030`) before touching offsets `+0x040` through `+0x087`

- `PrivateMemory` (1 bit):
    - If `0`, the VAD represents a section view (`MEM_IMAGE` or `MEM_MAPPED`). The kernel immediately knows it is a full `_MMVAD` (`0x88` bytes) and safely reads `Subsection` (`+0x048`).
        
- `VadType` (3 bits ):
    - Even when `PrivateMemory` is `1`, the kernel checks `VadType` (`0`-`7`).
        
    - For normal private memory, `VadType` is `0` (`VadNone`) telling the kernel the structure ends at `+0x040` (`_MMVAD_SHORT`).
        
    - If `VadType` is a specialized value such as `VadAwe` (`3`), `VadLargePages` (`5`), `VadDevicePhysicalMemory` (`1`), or `VadEnclave` the kernel knows a full `0x88` byte `_MMVAD` was allocated

```
//0x40 bytes (sizeof)
struct _MMVAD_SHORT
{
    union
    {
        struct
        {
            struct _MMVAD_SHORT* NextVad;                                   //0x0
            VOID* ExtraCreateInfo;                                          //0x8
        };
        struct _RTL_BALANCED_NODE VadNode;                                  //0x0
    };
    ULONG StartingVpn;                                                      //0x18
    ULONG EndingVpn;                                                        //0x1c
    UCHAR StartingVpnHigh;                                                  //0x20
    UCHAR EndingVpnHigh;                                                    //0x21
    UCHAR CommitChargeHigh;                                                 //0x22
    UCHAR SpareNT64VadUChar;                                                //0x23
    LONG ReferenceCount;                                                    //0x24
    struct _EX_PUSH_LOCK PushLock;                                          //0x28
    union
    {
        ULONG LongFlags;                                                    //0x30
        struct _MMVAD_FLAGS VadFlags;                                       //0x30
        struct _MM_PRIVATE_VAD_FLAGS PrivateVadFlags;                       //0x30
        struct _MM_GRAPHICS_VAD_FLAGS GraphicsVadFlags;                     //0x30
        struct _MM_SHARED_VAD_FLAGS SharedVadFlags;                         //0x30
        volatile ULONG VolatileVadLong;                                     //0x30
    } u;                                                                    //0x30
    union
    {
        ULONG LongFlags1;                                                   //0x34
        struct _MMVAD_FLAGS1 VadFlags1;                                     //0x34
    } u1;                                                                   //0x34
    struct _MI_VAD_EVENT_BLOCK* EventList;                                  //0x38
}; 
```

Key difference ( there are of course more - but in the context of what we have been saying ) between those two structure is that the `_MMVAD_SHORT` is missing the `_SUBSECTION` from the full 
[_MMVAD](https://www.vergiliusproject.com/kernels/x64/windows-10/22h2/_MMVAD)  that is integral part of how the memory is shared under the hood. The `+0x48` on the subsection is simply out of bounds for `_MMVAD_SHORT` so even if we would overlay the full `_MMVAD`  we would only get (`null`)

```
lkd> dt _MMVAD ffff8f0d3e8655a0
nt!_MMVAD
   +0x000 Core             : _MMVAD_SHORT
   +0x040 u2               : <anonymous-tag>
   +0x048 Subsection       : (null) 
   +0x050 FirstPrototypePte : 0xffff8f0d`3f65b7a0 _MMPTE
   +0x058 LastContiguousPte : 0xffff8f0d`3dab1a30 _MMPTE
   +0x060 ViewLinks        : _LIST_ENTRY [ 0xffff8f0d`3fad8c80 - 0xdf47363f`df473630 ]
   +0x070 VadsProcess      : 0x00000000`00000707 _EPROCESS
   +0x078 u4               : <anonymous-tag>
   +0x080 FileObject       : 0x00000002`00100c00 _FILE_OBJECT
```

### So what ? 

You might be sitting here thinking - ok that is nice and all but how is any of this relevant ? 
We started with simple question - what is the difference between `private` vs `un-sharable` memory ? And as we might see now one of them is "physically" unable to be shared on kernel level.. the other one - we will take a look at that one ( and how is it used in malware and what we can do against it ) in the next one. 



### Articles 
```
https://www.forrest-orr.net/post/malicious-memory-artifacts-part-i-dll-hollowing
https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping
https://ibraverse.ca/tech/windows-memory-management-deep-dive/
https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/section-objects-and-views
https://bsodtutorials.wordpress.com/2024/05/14/windows-address-translation-deep-dive-part-3/
```
