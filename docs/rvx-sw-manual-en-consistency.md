# NPX Software Development Manual: Data Consistency Management

## Overview

- NPX does not provide abstraction for hardware caches, so software-level consistency management is required in certain cases.

- With a default caching policy, data consistency management is not required.

- To enhance performance, users must explicitly assign variables to cacheable regions and manage their consistency manually.

!!! tip
    If you use `rvc_orca` or `rvc_orca_plus` and keep the automatically configured caching policy instead of setting it manually, data consistency management is not required.

    If you use a Rocket core (`rvc_rocket_big` or `rvc_rocket_opt`), manual data consistency management is always required.

## Prerequisites

- Users should understand caching mechanisms and cache architectures from a computer architecture perspective.

- It is necessary to understand how C code is executed at the hardware level.

- If not well understood, it is advisable to rely on the default caching policy without attempting manual performance optimization.

## Caching Policy

![](figures/cache-policy.png)

*Caching policy defined in `#(platform xml)`.*

- The caching policy can be defined in the `#(platform xml)` file (refer to the figure above).

- CACHING_NONE

    - The CPU does not cache any data.

- CACHING_SAFE

    - The CPU caches only data that does not require software-level consistency management.

- CACHING_MOST

    - The CPU aggressively caches most data to enhance performance.

    - It is the user’s responsibility to manage data consistency in software.

- Note: The caching region varies depending on the policy.

    |  | CACHING_NONE | CACHING_SAFE | CACHING_MOST |
    | :---: | :---: | :---: | :---: |
    | Start | - | Variable | `0x00000000` |
    | Last | - | Variable | `0xBFFFFFFF` |

## Cacheability of Variables

The cacheability of a variable depends on how it is declared in C code and on the caching policy.

```c
#include "ervp_variable_allocation.h"

// Cacheability                        // NONE  SAFE  MOST

const int coef[16] = { ... };          //  X     O     O    constant
int count;                             //  X     X     X    global (default)
NOTCACHED_DATA int done_flag;          //  X     X     X    global, NOTCACHED_DATA
CACHED_DATA int lut[1024];             //  X     X     △    global, CACHED_DATA
BIG_DATA int weight[65536] = { ... };  //  X     X     △    global, BIG_DATA
BIG_DATA_BSS int buffer[65536];        //  X     X     △    global, BIG_DATA_BSS

int main()                             // X/O    O     O    text (program code)
{
  int sum = 0;                         //  X     O     O    local
  int* data = malloc(4096);            //  X     X     △    dynamic
  ...
}
```

- O: Cached

- X: Not cached

- △: Cached, but consistency must be managed by software.

    - The user must include `core_dependent.h` and call `flush_cache()` where the data is shared with hardware IPs or other cores.

- To cache global variables for performance, use the attributes above (see [Caching Region Assignment](rvx-sw-manual-en-caching.md)).

- If a hardware IP accesses a local variable through a pointer, consistency management is required, but such usage generally reflects poor coding practice.
