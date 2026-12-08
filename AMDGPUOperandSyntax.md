Syntax of AMDGPU Instruction Operands
=====================================

::: {.contents local=""}
:::

Conventions
-----------

The following notation is used throughout this document:

>   Notation   Description
>   ---------- ---------------------------------------------------------
>   {0..N}     Any integer value in the range from 0 to N (inclusive).
>   \<x\>      Syntax and meaning of *x* are explained elsewhere.

Operands <a id="amdgpu_syn_operands"></a>
--------

### v (32-bit) <a id="amdgpu_synid_v"></a>

Vector registers. There are 256 32-bit vector registers.

A sequence of *vector* registers may be used to operate with more than
32 bits of data.

Assembler currently supports tuples with 1 to 12, 16 and 32 *vector*
registers.

> +----------------------------------+----------------------------------+
> | Syntax                           | Description                      |
> +==================================+==================================+
> | **v**\<N\>                       | A single 32-bit *vector*         |
> |                                  | register.                        |
> |                                  |                                  |
> |                                  | *N* must be a decimal            |
> |                                  | `integer number<amdgpu_synid_in  |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+
> | **v\[**\<N\>**\]**               | A single 32-bit *vector*         |
> |                                  | register.                        |
> |                                  |                                  |
> |                                  | *N* may be specified as an       |
> |                                  | `integer number<amdgpu_synid_in  |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"} or an                |
> |                                  | `absolute                        |
> |                                  |  expression<amdgpu_synid_absolut |
> |                                  | e_expression>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+
> | **v\[**\<N\>:\<K\>**\]**         | A sequence of (*K-N+1*) *vector* |
> |                                  | registers.                       |
> |                                  |                                  |
> |                                  | *N* and *K* may be specified as  |
> |                                  | `integer numbers<amdgpu_synid_in |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"} or                   |
> |                                  | `absolute                        |
> |                                  | expressions<amdgpu_synid_absolut |
> |                                  | e_expression>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+
> | **\[v**\<N\>, **v**\<N+1\>, \... | A sequence of (*K-N+1*) *vector* |
> | **v**\<K\>**\]**                 | registers.                       |
> |                                  |                                  |
> |                                  | Register indices must be         |
> |                                  | specified as decimal             |
> |                                  | `integer numbers<amdgpu_synid_in |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+

Note: *N* and *K* must satisfy the following conditions:

-   *N* \<= *K*.
-   0 \<= *N* \<= 255.
-   0 \<= *K* \<= 255.
-   *K-N+1* must be in the range from 1 to 12 or equal to 16 or 32.

GFX90A and GFX942 have an additional alignment requirement: pairs of
*vector* registers must be even-aligned (first register must be even).

Examples:

::: {.parsed-literal}
v255 v\[0\] v\[0:1\] v\[1:1\] v\[0:3\] v\[2\*2\] v\[1-1:2-1\] \[v252\]
\[v252,v253,v254,v255\]
:::

::: <a id="amdgpu_synid_nsa"></a>
**Non-Sequential Address (NSA) Syntax**
:::

GFX10+ *image* instructions may use special *NSA* (Non-Sequential
Address) syntax for *image addresses*:

> +---------------------------------+-----------------------------------+
> | Syntax                          | Description                       |
> +=================================+===================================+
> | **\[Vm**, **Vn**, \... **Vk\]** | A sequence of 32-bit *vector*     |
> |                                 | registers. Each register may be   |
> |                                 | specified using the syntax        |
> |                                 | defined                           |
> |                                 | `above<a                          |
> |                                 | mdgpu_synid_v>`{.interpreted-text |
> |                                 | role="ref"}.                      |
> |                                 |                                   |
> |                                 | In contrast with the standard     |
> |                                 | syntax, registers in *NSA*        |
> |                                 | sequence are not required to have |
> |                                 | consecutive indices. Moreover,    |
> |                                 | the same register may appear in   |
> |                                 | the sequence more than once.      |
> |                                 |                                   |
> |                                 | GFX11+ has an additional          |
> |                                 | limitation: if address size       |
> |                                 | occupies more than 5 dwords,      |
> |                                 | registers starting from the 5th   |
> |                                 | element must be contiguous.       |
> +---------------------------------+-----------------------------------+

Examples:

::: {.parsed-literal}
\[v32,v1,v\[2\]\] \[v\[32\],v\[1:1\],\[v2\]\] \[v4,v4,v4,v4\]
:::

### v (16-bit) <a id="amdgpu_synid_v16"></a>

16-bit vector registers. Each
`32-bit vector register<amdgpu_synid_v>`{.interpreted-text role="ref"}
is divided into two 16-bit low and high registers, so there are 512
16-bit vector registers.

Only VOP3, VOP3P and VINTERP instructions may access all 512 registers
(using `op_sel<amdgpu_synid_op_sel>`{.interpreted-text role="ref"}
modifier). VOP1, VOP2 and VOPC instructions may currently access only
128 low 16-bit registers using the syntax described below.

::: {.warning}
::: {.title}
Warning
:::

This section is incomplete. The support of 16-bit registers in the
assembler is still WIP.
:::

=================================================== ====================================================================

:   Syntax Description
    ===================================================
    ====================================================================
    **v**\<N\> A single 16-bit *vector* register (low half).
    ===================================================
    ====================================================================

Note: *N* must satisfy the following conditions:

-   0 \<= *N* \<= 127.

Examples:

::: {.parsed-literal}
v127
:::

### a <a id="amdgpu_synid_a"></a>

Accumulator registers. There are 256 32-bit accumulator registers.

A sequence of *accumulator* registers may be used to operate with more
than 32 bits of data.

Assembler currently supports tuples with 1 to 12, 16 and 32
*accumulator* registers.

> +----------------------+----------------------+----------------------+
> | Syntax               | Alternative Syntax   | Description          |
> |                      | (SP3)                |                      |
> +======================+======================+======================+
> | **a**\<N\>           | **acc**\<N\>         | A single 32-bit      |
> |                      |                      | *accumulator*        |
> |                      |                      | register.            |
> |                      |                      |                      |
> |                      |                      | *N* must be a        |
> |                      |                      | decimal              |
> |                      |                      | `in                  |
> |                      |                      | teger number<amdgpu_ |
> |                      |                      | synid_integer_number |
> |                      |                      | >`{.interpreted-text |
> |                      |                      | role="ref"}.         |
> +----------------------+----------------------+----------------------+
> | **a\[**\<N\>**\]**   | **acc\[**\<N\>**\]** | A single 32-bit      |
> |                      |                      | *accumulator*        |
> |                      |                      | register.            |
> |                      |                      |                      |
> |                      |                      | *N* may be specified |
> |                      |                      | as an                |
> |                      |                      | `in                  |
> |                      |                      | teger number<amdgpu_ |
> |                      |                      | synid_integer_number |
> |                      |                      | >`{.interpreted-text |
> |                      |                      | role="ref"} or an    |
> |                      |                      | `absolute exp        |
> |                      |                      | ression<amdgpu_synid |
> |                      |                      | _absolute_expression |
> |                      |                      | >`{.interpreted-text |
> |                      |                      | role="ref"}.         |
> +----------------------+----------------------+----------------------+
> | **a\                 | **acc\               | A sequence of        |
> | [**\<N\>:\<K\>**\]** | [**\<N\>:\<K\>**\]** | (*K-N+1*)            |
> |                      |                      | *accumulator*        |
> |                      |                      | registers.           |
> |                      |                      |                      |
> |                      |                      | *N* and *K* may be   |
> |                      |                      | specified as         |
> |                      |                      | `int                 |
> |                      |                      | eger numbers<amdgpu_ |
> |                      |                      | synid_integer_number |
> |                      |                      | >`{.interpreted-text |
> |                      |                      | role="ref"} or       |
> |                      |                      | `absolute expr       |
> |                      |                      | essions<amdgpu_synid |
> |                      |                      | _absolute_expression |
> |                      |                      | >`{.interpreted-text |
> |                      |                      | role="ref"}.         |
> +----------------------+----------------------+----------------------+
> | **\[a**\<N\>,        | **\[acc**\<N\>,      | A sequence of        |
> | **a**\<N+1\>, \...   | **acc**\<N+1\>, \... | (*K-N+1*)            |
> | **a**\<K\>**\]**     | **acc**\<K\>**\]**   | *accumulator*        |
> |                      |                      | registers.           |
> |                      |                      |                      |
> |                      |                      | Register indices     |
> |                      |                      | must be specified as |
> |                      |                      | decimal              |
> |                      |                      | `int                 |
> |                      |                      | eger numbers<amdgpu_ |
> |                      |                      | synid_integer_number |
> |                      |                      | >`{.interpreted-text |
> |                      |                      | role="ref"}.         |
> +----------------------+----------------------+----------------------+

Note: *N* and *K* must satisfy the following conditions:

-   *N* \<= *K*.
-   0 \<= *N* \<= 255.
-   0 \<= *K* \<= 255.
-   *K-N+1* must be in the range from 1 to 12 or equal to 16 or 32.

GFX90A and GFX942 have an additional alignment requirement: pairs of
*accumulator* registers must be even-aligned (first register must be
even).

Examples:

::: {.parsed-literal}
a255 a\[0\] a\[0:1\] a\[1:1\] a\[0:3\] a\[2\*2\] a\[1-1:2-1\] \[a252\]
\[a252,a253,a254,a255\]

acc0 acc\[1\] \[acc250\] \[acc2,acc3\]
:::

### s <a id="amdgpu_synid_s"></a>

Scalar 32-bit registers. The number of available *scalar* registers
depends on the GPU:

>   GPU      Number of *scalar* registers
>   -------- ------------------------------
>   GFX7     104
>   GFX8     102
>   GFX9     102
>   GFX10+   106

A sequence of *scalar* registers may be used to operate with more than
32 bits of data. Assembler currently supports tuples with 1 to 12, 16
and 32 *scalar* registers.

Pairs of *scalar* registers must be even-aligned (first register must be
even). Sequences of 4 and more *scalar* registers must be quad-aligned.

> +----------------------------------+----------------------------------+
> | Syntax                           | Description                      |
> +==================================+==================================+
> | **s**\<N\>                       | A single 32-bit *scalar*         |
> |                                  | register.                        |
> |                                  |                                  |
> |                                  | *N* must be a decimal            |
> |                                  | `integer number<amdgpu_synid_in  |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+
> | **s\[**\<N\>**\]**               | A single 32-bit *scalar*         |
> |                                  | register.                        |
> |                                  |                                  |
> |                                  | *N* may be specified as an       |
> |                                  | `integer number<amdgpu_synid_in  |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"} or an                |
> |                                  | `absolute                        |
> |                                  |  expression<amdgpu_synid_absolut |
> |                                  | e_expression>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+
> | **s\[**\<N\>:\<K\>**\]**         | A sequence of (*K-N+1*) *scalar* |
> |                                  | registers.                       |
> |                                  |                                  |
> |                                  | *N* and *K* may be specified as  |
> |                                  | `integer numbers<amdgpu_synid_in |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"} or                   |
> |                                  | `absolute                        |
> |                                  | expressions<amdgpu_synid_absolut |
> |                                  | e_expression>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+
> | **\[s**\<N\>, **s**\<N+1\>, \... | A sequence of (*K-N+1*) *scalar* |
> | **s**\<K\>**\]**                 | registers.                       |
> |                                  |                                  |
> |                                  | Register indices must be         |
> |                                  | specified as decimal             |
> |                                  | `integer numbers<amdgpu_synid_in |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+

Note: *N* and *K* must satisfy the following conditions:

-   *N* must be properly aligned based on the sequence size.
-   *N* \<= *K*.
-   0 \<= *N* \< *SMAX*, where *SMAX* is the number of available
    *scalar* registers.
-   0 \<= *K* \< *SMAX*, where *SMAX* is the number of available
    *scalar* registers.
-   *K-N+1* must be in the range from 1 to 12 or equal to 16 or 32.

Examples:

::: {.parsed-literal}
s0 s\[0\] s\[0:1\] s\[1:1\] s\[0:3\] s\[2\*2\] s\[1-1:2-1\] \[s4\]
\[s4,s5,s6,s7\]
:::

Examples of *scalar* registers with an invalid alignment:

::: {.parsed-literal}
s\[1:2\] s\[2:5\]
:::

### trap <a id="amdgpu_synid_trap"></a>

A set of trap handler registers:

-   `ttmp<amdgpu_synid_ttmp>`{.interpreted-text role="ref"}
-   `tba<amdgpu_synid_tba>`{.interpreted-text role="ref"}
-   `tma<amdgpu_synid_tma>`{.interpreted-text role="ref"}

### ttmp <a id="amdgpu_synid_ttmp"></a>

Trap handler temporary scalar registers, 32-bits wide. The number of
available *ttmp* registers depends on the GPU:

>   GPU      Number of *ttmp* registers
>   -------- ----------------------------
>   GFX7     12
>   GFX8     12
>   GFX9     16
>   GFX10+   16

A sequence of *ttmp* registers may be used to operate with more than 32
bits of data. Assembler currently supports tuples with 1 to 12 and 16
*ttmp* registers.

Pairs of *ttmp* registers must be even-aligned (first register must be
even). Sequences of 4 and more *ttmp* registers must be quad-aligned.

> +----------------------------------+----------------------------------+
> | Syntax                           | Description                      |
> +==================================+==================================+
> | **ttmp**\<N\>                    | A single 32-bit *ttmp* register. |
> |                                  |                                  |
> |                                  | *N* must be a decimal            |
> |                                  | `integer number<amdgpu_synid_in  |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+
> | **ttmp\[**\<N\>**\]**            | A single 32-bit *ttmp* register. |
> |                                  |                                  |
> |                                  | *N* may be specified as an       |
> |                                  | `integer number<amdgpu_synid_in  |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"} or an                |
> |                                  | `absolute                        |
> |                                  |  expression<amdgpu_synid_absolut |
> |                                  | e_expression>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+
> | **ttmp\[**\<N\>:\<K\>**\]**      | A sequence of (*K-N+1*) *ttmp*   |
> |                                  | registers.                       |
> |                                  |                                  |
> |                                  | *N* and *K* may be specified as  |
> |                                  | `integer numbers<amdgpu_synid_in |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"} or                   |
> |                                  | `absolute                        |
> |                                  | expressions<amdgpu_synid_absolut |
> |                                  | e_expression>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+
> | **\[ttmp**\<N\>,                 | A sequence of (*K-N+1*) *ttmp*   |
> | **ttmp**\<N+1\>, \...            | registers.                       |
> | **ttmp**\<K\>**\]**              |                                  |
> |                                  | Register indices must be         |
> |                                  | specified as decimal             |
> |                                  | `integer numbers<amdgpu_synid_in |
> |                                  | teger_number>`{.interpreted-text |
> |                                  | role="ref"}.                     |
> +----------------------------------+----------------------------------+

Note: *N* and *K* must satisfy the following conditions:

-   *N* must be properly aligned based on the sequence size.
-   *N* \<= *K*.
-   0 \<= *N* \< *TMAX*, where *TMAX* is the number of available *ttmp*
    registers.
-   0 \<= *K* \< *TMAX*, where *TMAX* is the number of available *ttmp*
    registers.
-   *K-N+1* must be in the range from 1 to 12 or equal to 16.

Examples:

::: {.parsed-literal}
ttmp0 ttmp\[0\] ttmp\[0:1\] ttmp\[1:1\] ttmp\[0:3\] ttmp\[2\*2\]
ttmp\[1-1:2-1\] \[ttmp4\] \[ttmp4,ttmp5,ttmp6,ttmp7\]
:::

Examples of *ttmp* registers with an invalid alignment:

::: {.parsed-literal}
ttmp\[1:2\] ttmp\[2:5\]
:::

### tba <a id="amdgpu_synid_tba"></a>

Trap base address, 64-bits wide. Holds the pointer to the current trap
handler program.

>   Syntax                Description                                            Availability
>   --------------------- ------------------------------------------------------ --------------
>   tba                   64-bit *trap base address* register.                   GFX7, GFX8
>   \[tba\]               64-bit *trap base address* register (an SP3 syntax).   GFX7, GFX8
>   \[tba\_lo,tba\_hi\]   64-bit *trap base address* register (an SP3 syntax).   GFX7, GFX8

High and low 32 bits of *trap base address* may be accessed as separate
registers:

>   Syntax        Description                                                     Availability
>   ------------- --------------------------------------------------------------- --------------
>   tba\_lo       Low 32 bits of *trap base address* register.                    GFX7, GFX8
>   tba\_hi       High 32 bits of *trap base address* register.                   GFX7, GFX8
>   \[tba\_lo\]   Low 32 bits of *trap base address* register (an SP3 syntax).    GFX7, GFX8
>   \[tba\_hi\]   High 32 bits of *trap base address* register (an SP3 syntax).   GFX7, GFX8

### tma <a id="amdgpu_synid_tma"></a>

Trap memory address, 64-bits wide.

>   Syntax                Description                                              Availability
>   --------------------- -------------------------------------------------------- --------------
>   tma                   64-bit *trap memory address* register.                   GFX7, GFX8
>   \[tma\]               64-bit *trap memory address* register (an SP3 syntax).   GFX7, GFX8
>   \[tma\_lo,tma\_hi\]   64-bit *trap memory address* register (an SP3 syntax).   GFX7, GFX8

High and low 32 bits of *trap memory address* may be accessed as
separate registers:

>   Syntax        Description                                                       Availability
>   ------------- ----------------------------------------------------------------- --------------
>   tma\_lo       Low 32 bits of *trap memory address* register.                    GFX7, GFX8
>   tma\_hi       High 32 bits of *trap memory address* register.                   GFX7, GFX8
>   \[tma\_lo\]   Low 32 bits of *trap memory address* register (an SP3 syntax).    GFX7, GFX8
>   \[tma\_hi\]   High 32 bits of *trap memory address* register (an SP3 syntax).   GFX7, GFX8

### flat\_scratch <a id="amdgpu_synid_flat_scratch"></a>

Flat scratch address, 64-bits wide. Holds the base address of scratch
memory.

>   Syntax                                    Description
>   ----------------------------------------- ---------------------------------------------------------
>   flat\_scratch                             64-bit *flat scratch* address register.
>   \[flat\_scratch\]                         64-bit *flat scratch* address register (an SP3 syntax).
>   \[flat\_scratch\_lo,flat\_scratch\_hi\]   64-bit *flat scratch* address register (an SP3 syntax).

High and low 32 bits of *flat scratch* address may be accessed as
separate registers:

>   Syntax                  Description
>   ----------------------- ------------------------------------------------------------------
>   flat\_scratch\_lo       Low 32 bits of *flat scratch* address register.
>   flat\_scratch\_hi       High 32 bits of *flat scratch* address register.
>   \[flat\_scratch\_lo\]   Low 32 bits of *flat scratch* address register (an SP3 syntax).
>   \[flat\_scratch\_hi\]   High 32 bits of *flat scratch* address register (an SP3 syntax).

### xnack\_mask[]<a id="amdgpu_synid_xnack"></a> <a id="amdgpu_synid_xnack_mask"></a>

Xnack mask, 64-bits wide. Holds a 64-bit mask of which threads received
an *XNACK* due to a vector memory operation.

For availability of *xnack* feature, refer to
`this table<amdgpu-processors>`{.interpreted-text role="ref"}.

>   Syntax                                Description
>   ------------------------------------- -----------------------------------------------
>   xnack\_mask                           64-bit *xnack mask* register.
>   \[xnack\_mask\]                       64-bit *xnack mask* register (an SP3 syntax).
>   \[xnack\_mask\_lo,xnack\_mask\_hi\]   64-bit *xnack mask* register (an SP3 syntax).

High and low 32 bits of *xnack mask* may be accessed as separate
registers:

>   Syntax                Description
>   --------------------- --------------------------------------------------------
>   xnack\_mask\_lo       Low 32 bits of *xnack mask* register.
>   xnack\_mask\_hi       High 32 bits of *xnack mask* register.
>   \[xnack\_mask\_lo\]   Low 32 bits of *xnack mask* register (an SP3 syntax).
>   \[xnack\_mask\_hi\]   High 32 bits of *xnack mask* register (an SP3 syntax).

### vcc[]<a id="amdgpu_synid_vcc_lo"></a>[]<a id="amdgpu_synid_vcc"></a> <a id="amdgpu_synid_vcc_hi"></a>

Vector condition code, 64-bits wide. A bit mask with one bit per thread;
it holds the result of a vector compare operation.

Note that GFX10+ H/W does not use high 32 bits of *vcc* in *wave32*
mode.

>   Syntax                Description
>   --------------------- ----------------------------------------------------------
>   vcc                   64-bit *vector condition code* register.
>   \[vcc\]               64-bit *vector condition code* register (an SP3 syntax).
>   \[vcc\_lo,vcc\_hi\]   64-bit *vector condition code* register (an SP3 syntax).

High and low 32 bits of *vector condition code* may be accessed as
separate registers:

>   Syntax        Description
>   ------------- -------------------------------------------------------------------
>   vcc\_lo       Low 32 bits of *vector condition code* register.
>   vcc\_hi       High 32 bits of *vector condition code* register.
>   \[vcc\_lo\]   Low 32 bits of *vector condition code* register (an SP3 syntax).
>   \[vcc\_hi\]   High 32 bits of *vector condition code* register (an SP3 syntax).

### m0 <a id="amdgpu_synid_m0"></a>

A 32-bit memory register. It has various uses, including register
indexing and bounds checking.

>   Syntax   Description
>   -------- ---------------------------------------------
>   m0       A 32-bit *memory* register.
>   \[m0\]   A 32-bit *memory* register (an SP3 syntax).

### exec[]<a id="amdgpu_synid_exec_lo"></a>[]<a id="amdgpu_synid_exec"></a> <a id="amdgpu_synid_exec_hi"></a>

Execute mask, 64-bits wide. A bit mask with one bit per thread, which is
applied to vector instructions and controls which threads execute and
which ignore the instruction.

Note that GFX10+ H/W does not use high 32 bits of *exec* in *wave32*
mode.

>   Syntax                  Description
>   ----------------------- -------------------------------------------------
>   exec                    64-bit *execute mask* register.
>   \[exec\]                64-bit *execute mask* register (an SP3 syntax).
>   \[exec\_lo,exec\_hi\]   64-bit *execute mask* register (an SP3 syntax).

High and low 32 bits of *execute mask* may be accessed as separate
registers:

>   Syntax         Description
>   -------------- ----------------------------------------------------------
>   exec\_lo       Low 32 bits of *execute mask* register.
>   exec\_hi       High 32 bits of *execute mask* register.
>   \[exec\_lo\]   Low 32 bits of *execute mask* register (an SP3 syntax).
>   \[exec\_hi\]   High 32 bits of *execute mask* register (an SP3 syntax).

### vccz <a id="amdgpu_synid_vccz"></a>

A single bit flag indicating that the
`vcc<amdgpu_synid_vcc>`{.interpreted-text role="ref"} is all zeros.

Note: when GFX10+ operates in *wave32* mode, this register reflects the
state of `vcc_lo<amdgpu_synid_vcc_lo>`{.interpreted-text role="ref"}.

### execz <a id="amdgpu_synid_execz"></a>

A single bit flag indicating that the
`exec<amdgpu_synid_exec>`{.interpreted-text role="ref"} is all zeros.

Note: when GFX10+ operates in *wave32* mode, this register reflects the
state of `exec_lo<amdgpu_synid_exec>`{.interpreted-text role="ref"}.

### scc <a id="amdgpu_synid_scc"></a>

A single bit flag indicating the result of a scalar compare operation.

### lds\_direct <a id="amdgpu_synid_lds_direct"></a>

A special operand which supplies a 32-bit value fetched from *LDS*
memory using `m0<amdgpu_synid_m0>`{.interpreted-text role="ref"} as an
address.

### null <a id="amdgpu_synid_null"></a>

This is a special operand that may be used as a source or a destination.

When used as a destination, the result of the operation is discarded.

When used as a source, it supplies zero value.

### inline constant <a id="amdgpu_synid_constant"></a>

An *inline constant* is an integer or a floating-point value encoded as
a part of an instruction. Compare *inline constants* with
`literals<amdgpu_synid_literal>`{.interpreted-text role="ref"}.

Inline constants include:

-   `Integer inline constants<amdgpu_synid_iconst>`{.interpreted-text
    role="ref"};
-   `Floating-point inline constants<amdgpu_synid_fconst>`{.interpreted-text
    role="ref"};
-   `Inline values<amdgpu_synid_ival>`{.interpreted-text role="ref"}.

If a number may be encoded as either a
`literal<amdgpu_synid_literal>`{.interpreted-text role="ref"} or a
`constant<amdgpu_synid_constant>`{.interpreted-text role="ref"}, the
assembler selects the latter encoding as more efficient.

#### iconst <a id="amdgpu_synid_iconst"></a>

An `integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"} encoded as an *inline constant*.

Only a small fraction of integer numbers may be encoded as *inline
constants*. They are enumerated in the table below. Other integer
numbers are encoded as
`literals<amdgpu_synid_literal>`{.interpreted-text role="ref"}.

>   Value       Note
>   ----------- ------------------------------------
>   {0..64}     Positive integer inline constants.
>   {-16..-1}   Negative integer inline constants.

#### fconst <a id="amdgpu_synid_fconst"></a>

A
`floating-point number<amdgpu_synid_floating-point_number>`{.interpreted-text
role="ref"} encoded as an *inline constant*.

Only a small fraction of floating-point numbers may be encoded as
*inline constants*. They are enumerated in the table below. Other
floating-point numbers are encoded as
`literals<amdgpu_synid_literal>`{.interpreted-text role="ref"}.

>   Value                 Note                                                   Availability
>   --------------------- ------------------------------------------------------ --------------
>   0.0                   The same as integer constant 0.                        All GPUs
>   0.5                   Floating-point constant 0.5                            All GPUs
>   1.0                   Floating-point constant 1.0                            All GPUs
>   2.0                   Floating-point constant 2.0                            All GPUs
>   4.0                   Floating-point constant 4.0                            All GPUs
>   -0.5                  Floating-point constant -0.5                           All GPUs
>   -1.0                  Floating-point constant -1.0                           All GPUs
>   -2.0                  Floating-point constant -2.0                           All GPUs
>   -4.0                  Floating-point constant -4.0                           All GPUs
>   0.1592                1.0/(2.0\*pi). Use only for 16-bit operands.           GFX8+
>   0.15915494            1.0/(2.0\*pi). Use only for 16- and 32-bit operands.   GFX8+
>   0.15915494309189532   1.0/(2.0\*pi).                                         GFX8+

::: {.warning}
::: {.title}
Warning
:::

Floating-point inline constants cannot be used with *16-bit integer*
operands. Assembler encodes these values as literals.
:::

#### ival <a id="amdgpu_synid_ival"></a>

A symbolic operand encoded as an *inline constant*. These operands
provide read-only access to H/W registers.

>   Syntax                    Alternative Syntax (SP3)       Note                                           Availability
>   ------------------------- ------------------------------ ---------------------------------------------- --------------
>   shared\_base              src\_shared\_base              Base address of shared memory region.          GFX9+
>   shared\_limit             src\_shared\_limit             Address of the end of shared memory region.    GFX9+
>   private\_base             src\_private\_base             Base address of private memory region.         GFX9+
>   private\_limit            src\_private\_limit            Address of the end of private memory region.   GFX9+
>   pops\_exiting\_wave\_id   src\_pops\_exiting\_wave\_id   A dedicated counter for POPS.                  GFX9, GFX10

### literal <a id="amdgpu_synid_literal"></a>

A *literal* is a 64-bit value encoded as a separate 32-bit dword in the
instruction stream. Compare *literals* with
`inline constants<amdgpu_synid_constant>`{.interpreted-text role="ref"}.

If a number may be encoded as either a
`literal<amdgpu_synid_literal>`{.interpreted-text role="ref"} or an
`inline constant<amdgpu_synid_constant>`{.interpreted-text role="ref"},
assembler selects the latter encoding as more efficient.

Literals may be specified as
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"},
`floating-point numbers<amdgpu_synid_floating-point_number>`{.interpreted-text
role="ref"},
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"} or
`relocatable expressions<amdgpu_synid_relocatable_expression>`{.interpreted-text
role="ref"}.

An instruction may use only one literal, but several operands may refer
to the same literal.

### uimm8 <a id="amdgpu_synid_uimm8"></a>

An 8-bit `integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}. The value must be in the range 0..0xFF.

### uimm32 <a id="amdgpu_synid_uimm32"></a>

A 32-bit `integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}. The value must be in the range 0..0xFFFFFFFF.

### uimm20 <a id="amdgpu_synid_uimm20"></a>

A 20-bit `integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

The value must be in the range 0..0xFFFFF.

### simm16 <a id="amdgpu_synid_simm16"></a>

A 16-bit `integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

The value must be in the range -0x8000..0x7FFF.

### simm21 <a id="amdgpu_synid_simm21"></a>

A 21-bit `integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

The value must be in the range -0x100000..0x0FFFFF.

### simm8 <a id="amdgpu_synid_simm8"></a>

An 8-bit `integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

### off <a id="amdgpu_synid_off"></a>

A special entity which indicates that the value of this operand is not
used.

>   Syntax   Description
>   -------- ------------------------------
>   off      Indicates an unused operand.

Numbers <a id="amdgpu_synid_number"></a>
-------

### Integer Numbers <a id="amdgpu_synid_integer_number"></a>

Integer numbers are 64 bits wide. They are converted to
`expected operand type<amdgpu_syn_instruction_type>`{.interpreted-text
role="ref"} as described `here<amdgpu_synid_int_conv>`{.interpreted-text
role="ref"}.

Integer numbers may be specified in binary, octal, hexadecimal and
decimal formats:

>   Format        Syntax                                      Example
>   ------------- ------------------------------------------- ---------
>   Decimal       \[-\]?\[1-9\]\[0-9\]\*                      -1234
>   Binary        \[-\]?0b\[01\]+                             0b1010
>   Octal         \[-\]?0\[0-7\]+                             010
>   Hexadecimal   \[-\]?0x\[0-9a-fA-F\]+                      0xff
>                 \[-\]?\[0x\]?\[0-9\]\[0-9a-fA-F\]\*\[hH\]   0ffh

### Floating-Point Numbers <a id="amdgpu_synid_floating-point_number"></a>

All floating-point numbers are handled as double (64 bits wide). They
are converted to
`expected operand type<amdgpu_syn_instruction_type>`{.interpreted-text
role="ref"} as described `here<amdgpu_synid_fp_conv>`{.interpreted-text
role="ref"}.

Floating-point numbers may be specified in hexadecimal and decimal
formats:

> +-------------+-----------------+-----------------+-----------------+
> | Format      | Syntax          | Examples        | Note            |
> +=============+=================+=================+=================+
> | Decimal     | \[-\]?\         | -1.234, 234e2   | Must include    |
> |             | [0-9\]*\[.\]\[0 |                 | either a        |
> | Hexadecimal | -9\]*(\[eE\]\[+ | -0x1afp-10,     | decimal         |
> |             | -\]?\[0-9\]\*)? | 0x.1afp10       | separator or an |
> |             |                 |                 | exponent.       |
> |             | \[-\]0          |                 |                 |
> |             | x\[0-9a-fA-F\]* |                 |                 |
> |             | (.\[0-9a-fA-F\] |                 |                 |
> |             | *)?\[pP\]\[+-\] |                 |                 |
> |             | ?\[0-9a-fA-F\]+ |                 |                 |
> +-------------+-----------------+-----------------+-----------------+

Expressions <a id="amdgpu_synid_expression"></a>
-----------

An expression is evaluated to a 64-bit integer. Note that floating-point
expressions are not supported.

There are two kinds of expressions:

-   `Absolute<amdgpu_synid_absolute_expression>`{.interpreted-text
    role="ref"}.
-   `Relocatable<amdgpu_synid_relocatable_expression>`{.interpreted-text
    role="ref"}.

### Absolute Expressions <a id="amdgpu_synid_absolute_expression"></a>

The value of an absolute expression does not change after program
relocation. Absolute expressions must not include unassigned and
relocatable values such as labels.

Absolute expressions are evaluated to 64-bit integer values and
converted to
`expected operand type<amdgpu_syn_instruction_type>`{.interpreted-text
role="ref"} as described `here<amdgpu_synid_int_conv>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
x = -1 y = x + 10
:::

### Relocatable Expressions <a id="amdgpu_synid_relocatable_expression"></a>

The value of a relocatable expression depends on program relocation.

Note that use of relocatable expressions is limited to branch targets
and 32-bit integer operands.

A relocatable expression is evaluated to a 64-bit integer value, which
depends on operand kind and
`relocation type<amdgpu-relocation-records>`{.interpreted-text
role="ref"} of symbol(s) used in the expression. For example, if an
instruction refers to a label, this reference is evaluated to an offset
from the address after the instruction to the label address:

::: {.parsed-literal}
label: v\_add\_co\_u32\_e32 v0, vcc, label, v1 // \'label\' operand is
evaluated to -4
:::

Note that values of relocatable expressions are usually unknown at
assembly time; they are resolved later by a linker and converted to
`expected operand type<amdgpu_syn_instruction_type>`{.interpreted-text
role="ref"} as described `here<amdgpu_synid_rl_conv>`{.interpreted-text
role="ref"}.

### Operands and Operations

Expressions are composed of 64-bit integer operands and operations.
Operands include
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} and `symbols<amdgpu_synid_symbol>`{.interpreted-text
role="ref"}.

Expressions may also use \".\" which is a reference to the current PC
(program counter).

`Unary<amdgpu_synid_expression_un_op>`{.interpreted-text role="ref"} and
`binary<amdgpu_synid_expression_bin_op>`{.interpreted-text role="ref"}
operations produce 64-bit integer results.

### Syntax of Expressions

Syntax of expressions is shown below:

    expr ::= expr binop expr | primaryexpr ;

    primaryexpr ::= '(' expr ')' | symbol | number | '.' | unop primaryexpr ;

    binop ::= '&&'
            | '||'
            | '|'
            | '^'
            | '&'
            | '!'
            | '=='
            | '!='
            | '<>'
            | '<'
            | '<='
            | '>'
            | '>='
            | '<<'
            | '>>'
            | '+'
            | '-'
            | '*'
            | '/'
            | '%' ;

    unop ::= '~'
           | '+'
           | '-'
           | '!' ;

### Binary Operators <a id="amdgpu_synid_expression_bin_op"></a>

Binary operators are described in the following table. They operate on
and produce 64-bit integers. Operators with higher priority are
performed first.

> +----------+----------+------------------------------------------+
> | Operator | Priority | Meaning                                  |
> +==========+==========+==========================================+
> | > \*     | > 5      | Integer multiplication.                  |
> +----------+----------+------------------------------------------+
> | > /      | > 5      | Integer division.                        |
> +----------+----------+------------------------------------------+
> | > \%     | > 5      | Integer signed remainder.                |
> +----------+----------+------------------------------------------+
> | > \+     | > 4      | Integer addition.                        |
> +----------+----------+------------------------------------------+
> | > \-     | > 4      | Integer subtraction.                     |
> +----------+----------+------------------------------------------+
> | > \<\<   | > 3      | Integer shift left.                      |
> +----------+----------+------------------------------------------+
> | > \>\>   | > 3      | Logical shift right.                     |
> +----------+----------+------------------------------------------+
> | > ==     | > 2      | Equality comparison.                     |
> +----------+----------+------------------------------------------+
> | > !=     | > 2      | Inequality comparison.                   |
> +----------+----------+------------------------------------------+
> | > \<\>   | > 2      | Inequality comparison.                   |
> +----------+----------+------------------------------------------+
> | > \<     | > 2      | Signed less than comparison.             |
> +----------+----------+------------------------------------------+
> | > \<=    | > 2      | Signed less than or equal comparison.    |
> +----------+----------+------------------------------------------+
> | > \>     | > 2      | Signed greater than comparison.          |
> +----------+----------+------------------------------------------+
> | > \>=    | > 2      | Signed greater than or equal comparison. |
> +----------+----------+------------------------------------------+
> | > \|     | > 1      | Bitwise or.                              |
> +----------+----------+------------------------------------------+
> | > \^     | > 1      | Bitwise xor.                             |
> +----------+----------+------------------------------------------+
> | > &      | > 1      | Bitwise and.                             |
> +----------+----------+------------------------------------------+
> | > &&     | > 0      | Logical and.                             |
> +----------+----------+------------------------------------------+
> | > \|\|   | > 0      | Logical or.                              |
> +----------+----------+------------------------------------------+

### Unary Operators <a id="amdgpu_synid_expression_un_op"></a>

Unary operators are described in the following table. They operate on
and produce 64-bit integers.

> +----------+----------------------+
> | Operator | Meaning              |
> +==========+======================+
> | > !      | Logical negation.    |
> +----------+----------------------+
> | > \~     | Bitwise negation.    |
> +----------+----------------------+
> | > \+     | Integer unary plus.  |
> +----------+----------------------+
> | > \-     | Integer unary minus. |
> +----------+----------------------+

### Symbols <a id="amdgpu_synid_symbol"></a>

A symbol is a named 64-bit integer value, representing a relocatable
address or an absolute (non-relocatable) number.

Symbol names have the following syntax:

:   `[a-zA-Z_.][a-zA-Z0-9_$.@]*`

The table below provides several examples of syntax used for symbol
definition.

>   Syntax              Meaning
>   ------------------- ----------------------------------------------------------
>   .globl \<S\>        Declares a global symbol S without assigning it a value.
>   .set \<S\>, \<E\>   Assigns the value of an expression E to a symbol S.
>   \<S\> = \<E\>       Assigns the value of an expression E to a symbol S.
>   \<S\>:              Declares a label S and assigns it the current PC value.

A symbol may be used before it is declared or assigned; unassigned
symbols are assumed to be PC-relative.

Additional information about symbols may be found
`here<amdgpu-symbols>`{.interpreted-text role="ref"}.

Type and Size Conversion <a id="amdgpu_synid_conv"></a>
------------------------

This section describes what happens when a 64-bit
`integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"}, a
`floating-point number<amdgpu_synid_floating-point_number>`{.interpreted-text
role="ref"} or an
`expression<amdgpu_synid_expression>`{.interpreted-text role="ref"} is
used for an operand which has a different type or size.

### Conversion of Integer Values <a id="amdgpu_synid_int_conv"></a>

Instruction operands may be specified as 64-bit
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}. These values are converted to the
`expected operand type<amdgpu_syn_instruction_type>`{.interpreted-text
role="ref"} using the following steps:

1\. *Validation*. Assembler checks if the input value may be truncated
without loss to the required *truncation width* (see the table below).
There are two cases when this operation is enabled:

> -   The truncated bits are all 0.
> -   The truncated bits are all 1 and the value after truncation has
>     its MSB bit set.

In all other cases, the assembler triggers an error.

2\. *Conversion*. The input value is converted to the expected type as
described in the table below. Depending on operand kind, this conversion
is performed by either assembler or AMDGPU H/W (or both).

>   Expected type   Truncation Width   Conversion     Description
>   --------------- ------------------ -------------- ----------------------------------------------------------------------------------------------------
>   i16, u16, b16   16                 num.u16        Truncate to 16 bits.
>   i32, u32, b32   32                 num.u32        Truncate to 32 bits.
>   i64             32                 {-1,num.i32}   Truncate to 32 bits and then sign-extend the result to 64 bits.
>   u64, b64        32                 {0,num.u32}    Truncate to 32 bits and then zero-extend the result to 64 bits.
>   f16             16                 num.u16        Use low 16 bits as an f16 value.
>   f32             32                 num.u32        Use low 32 bits as an f32 value.
>   f64             32                 {num.u32,0}    Use low 32 bits of the number as high 32 bits of the result; low 32 bits of the result are zeroed.

Examples of enabled conversions:

::: {.parsed-literal}
// GFX9

v\_add\_u16 v0, -1, 0 // src0 = 0xFFFF v\_add\_f16 v0, -1, 0 // src0 =
0xFFFF (NaN) // v\_add\_u32 v0, -1, 0 // src0 = 0xFFFFFFFF v\_add\_f32
v0, -1, 0 // src0 = 0xFFFFFFFF (NaN) // v\_add\_u16 v0, 0xff00, v0 //
src0 = 0xff00 v\_add\_u16 v0, 0xffffffffffffff00, v0 // src0 = 0xff00
v\_add\_u16 v0, -256, v0 // src0 = 0xff00 // s\_bfe\_i64 s\[0:1\],
0xffefffff, s3 // src0 = 0xffffffffffefffff s\_bfe\_u64 s\[0:1\],
0xffefffff, s3 // src0 = 0x00000000ffefffff v\_ceil\_f64\_e32 v\[0:1\],
0xffefffff // src0 = 0xffefffff00000000 (-1.7976922776554302e308) // x =
0xffefffff // s\_bfe\_i64 s\[0:1\], x, s3 // src0 = 0xffffffffffefffff
s\_bfe\_u64 s\[0:1\], x, s3 // src0 = 0x00000000ffefffff
v\_ceil\_f64\_e32 v\[0:1\], x // src0 = 0xffefffff00000000
(-1.7976922776554302e308)
:::

Examples of disabled conversions:

::: {.parsed-literal}
// GFX9

v\_add\_u16 v0, 0x1ff00, v0 // truncated bits are not all 0 or 1
v\_add\_u16 v0, 0xffffffffffff00ff, v0 // truncated bits do not match
MSB of the result
:::

### Conversion of Floating-Point Values <a id="amdgpu_synid_fp_conv"></a>

Instruction operands may be specified as 64-bit
`floating-point numbers<amdgpu_synid_floating-point_number>`{.interpreted-text
role="ref"}. These values are converted to the
`expected operand type<amdgpu_syn_instruction_type>`{.interpreted-text
role="ref"} using the following steps:

1\. *Validation*. Assembler checks if the input f64 number can be
converted to the *required floating-point type* (see the table below)
without overflow or underflow. Precision lost is allowed. If this
conversion is not possible, the assembler triggers an error.

2\. *Conversion*. The input value is converted to the expected type as
described in the table below. Depending on operand kind, this is
performed by either assembler or AMDGPU H/W (or both).

> +---------------+----------------+----------------+----------------+
> | Expected type | Required FP    | Conversion     | Description    |
> |               | Type           |                |                |
> +===============+================+================+================+
> | i16, u16, b16 | f16            | f16(num)       | Convert to f16 |
> |               |                |                | and use bits   |
> |               |                |                | of the result  |
> |               |                |                | as an integer  |
> |               |                |                | value. The     |
> |               |                |                | value has to   |
> |               |                |                | be encoded as  |
> |               |                |                | a literal, or  |
> |               |                |                | an error       |
> |               |                |                | occurs. Note   |
> |               |                |                | that the value |
> |               |                |                | cannot be      |
> |               |                |                | encoded as an  |
> |               |                |                | inline         |
> |               |                |                | constant.      |
> +---------------+----------------+----------------+----------------+
> | i32, u32, b32 | f32            | f32(num)       | Convert to f32 |
> |               |                |                | and use bits   |
> |               |                |                | of the result  |
> |               |                |                | as an integer  |
> |               |                |                | value.         |
> +---------------+----------------+----------------+----------------+
> | i64, u64, b64 | \-             | \-             | Conversion     |
> |               |                |                | disabled.      |
> +---------------+----------------+----------------+----------------+
> | f16           | f16            | f16(num)       | Convert to     |
> |               |                |                | f16.           |
> +---------------+----------------+----------------+----------------+
> | f32           | f32            | f32(num)       | Convert to     |
> |               |                |                | f32.           |
> +---------------+----------------+----------------+----------------+
> | f64           | f64            | {num.u32.hi,0} | Use high 32    |
> |               |                |                | bits of the    |
> |               |                |                | number as high |
> |               |                |                | 32 bits of the |
> |               |                |                | result;        |
> |               |                |                | zero-fill low  |
> |               |                |                | 32 bits of the |
> |               |                |                | result.        |
> |               |                |                |                |
> |               |                |                | Note that the  |
> |               |                |                | result may     |
> |               |                |                | differ from    |
> |               |                |                | the original   |
> |               |                |                | number.        |
> +---------------+----------------+----------------+----------------+

Examples of enabled conversions:

::: {.parsed-literal}
// GFX9

v\_add\_f16 v0, 1.0, 0 // src0 = 0x3C00 (1.0) v\_add\_u16 v0, 1.0, 0 //
src0 = 0x3C00 // v\_add\_f32 v0, 1.0, 0 // src0 = 0x3F800000 (1.0)
v\_add\_u32 v0, 1.0, 0 // src0 = 0x3F800000

> // src0 before conversion: // 1.7976931348623157e308 =
> 0x7fefffffffffffff // src0 after conversion: // 1.7976922776554302e308
> = 0x7fefffff00000000

v\_ceil\_f64 v\[0:1\], 1.7976931348623157e308

v\_add\_f16 v1, 65500.0, v2 // ok for f16. v\_add\_f32 v1, 65600.0, v2
// ok for f32, but would result in overflow for f16.
:::

Examples of disabled conversions:

::: {.parsed-literal}
// GFX9

v\_add\_f16 v1, 65600.0, v2 // overflow
:::

### Conversion of Relocatable Values <a id="amdgpu_synid_rl_conv"></a>

`Relocatable expressions<amdgpu_synid_relocatable_expression>`{.interpreted-text
role="ref"} may be used with 32-bit integer operands and jump targets.

When the value of a relocatable expression is resolved by a linker, it
is converted as needed and truncated to the operand size. The conversion
depends on
`relocation type<amdgpu-relocation-records>`{.interpreted-text
role="ref"} and operand kind.

For example, when a 32-bit operand of an instruction refers to a
relocatable expression *expr*, this reference is evaluated to a 64-bit
offset from the address after the instruction to the address being
referenced, *counted in bytes*. Then the value is truncated to 32 bits
and encoded as a literal:

::: {.parsed-literal}
expr = . v\_add\_co\_u32\_e32 v0, vcc, expr, v1 // \'expr\' operand is
evaluated to -4 // and then truncated to 0xFFFFFFFC
:::

As another example, when a branch instruction refers to a label, this
reference is evaluated to an offset from the address after the
instruction to the label address, *counted in dwords*. Then the value is
truncated to 16 bits:

::: {.parsed-literal}
label: s\_branch label // \'label\' operand is evaluated to -1 and
truncated to 0xFFFF
:::
