Syntax of AMDGPU Instruction Modifiers
======================================

::: {.contents local=""}
:::

Conventions
-----------

The following notation is used throughout this document:

>   Notation   Description
>   ---------- ---------------------------------------------------------
>   {0..N}     Any integer value in the range from 0 to N (inclusive).
>   \<x\>      Syntax and meaning of *x* are explained elsewhere.

Modifiers <a id="amdgpu_syn_modifiers"></a>
---------

### DS Modifiers

#### offset0 <a id="amdgpu_synid_ds_offset80"></a>

Specifies the first 8-bit offset, in bytes. The default value is 0.

Used with DS instructions that expect two addresses.

>   Syntax              Description
>   ------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset0:{0..0xFF}   Specifies an unsigned 8-bit offset as a positive `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset0:0xff offset0:2-x offset0:-x-y
:::

#### offset1 <a id="amdgpu_synid_ds_offset81"></a>

Specifies the second 8-bit offset, in bytes. The default value is 0.

Used with DS instructions that expect two addresses.

>   Syntax              Description
>   ------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset1:{0..0xFF}   Specifies an unsigned 8-bit offset as a positive `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset1:0xff offset1:2-x offset1:-x-y
:::

#### offset <a id="amdgpu_synid_ds_offset16"></a>

Specifies a 16-bit offset, in bytes. The default value is 0.

Used with DS instructions that expect a single address.

>   Syntax               Description
>   -------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset:{0..0xFFFF}   Specifies an unsigned 16-bit offset as a positive `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset:65535 offset:0xffff offset:-x-y
:::

#### swizzle pattern <a id="amdgpu_synid_sw_offset16"></a>

This is a special modifier that may be used with *ds\_swizzle\_b32*
instruction only. It specifies a swizzle pattern in numeric or symbolic
form. The default value is 0.

> +----------------------------------+----------------------------------+
> | Syntax                           | Description                      |
> +==================================+==================================+
> | offset:{0..0xFFFF}               | Specifies a 16-bit swizzle       |
> |                                  | pattern.                         |
> +----------------------------------+----------------------------------+
> | offset:swizzle(QUAD\_P           | Specifies a quad permute mode    |
> | ERM,{0..3},{0..3},{0..3},{0..3}) | pattern                          |
> |                                  |                                  |
> |                                  | Each number is a lane *id*.      |
> +----------------------------------+----------------------------------+
> | offset:swizzle(BITMASK\_PERM,    | Specifies a bitmask permute mode |
> | \"\<mask\>\")                    | pattern.                         |
> |                                  |                                  |
> |                                  | The pattern converts a 5-bit     |
> |                                  | lane *id* to another lane *id*   |
> |                                  | with which the lane interacts.   |
> |                                  |                                  |
> |                                  | The *mask* is a 5-character      |
> |                                  | sequence which specifies how to  |
> |                                  | transform the bits of the lane   |
> |                                  | *id*.                            |
> |                                  |                                  |
> |                                  | The following characters are     |
> |                                  | allowed:                         |
> |                                  |                                  |
> |                                  | -   \"0\" - set bit to 0.        |
> |                                  | -   \"1\" - set bit to 1.        |
> |                                  | -   \"p\" - preserve bit.        |
> |                                  | -   \"i\" - inverse bit.         |
> +----------------------------------+----------------------------------+
> | offset:s                         | Specifies a broadcast mode.      |
> | wizzle(BROADCAST,{2..32},{0..N}) |                                  |
> |                                  | Broadcasts the value of any      |
> |                                  | particular lane to all lanes in  |
> |                                  | its group.                       |
> |                                  |                                  |
> |                                  | The first numeric parameter is a |
> |                                  | group size and must be equal to  |
> |                                  | 2, 4, 8, 16 or 32.               |
> |                                  |                                  |
> |                                  | The second numeric parameter is  |
> |                                  | an index of the lane being       |
> |                                  | broadcast.                       |
> |                                  |                                  |
> |                                  | The index must not exceed group  |
> |                                  | size.                            |
> +----------------------------------+----------------------------------+
> | offset:swizzle(SWAP,{1..16})     | Specifies a swap mode.           |
> |                                  |                                  |
> |                                  | Swaps the neighboring groups of  |
> |                                  | 1, 2, 4, 8 or 16 lanes.          |
> +----------------------------------+----------------------------------+
> | offset:swizzle(REVERSE,{2..32})  | Specifies a reverse mode.        |
> |                                  |                                  |
> |                                  | Reverses the lanes for groups of |
> |                                  | 2, 4, 8, 16 or 32 lanes.         |
> +----------------------------------+----------------------------------+

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
offset:255 offset:0xffff offset:swizzle(QUAD\_PERM, 0, 1, 2, 3)
offset:swizzle(BITMASK\_PERM, \"01pi0\") offset:swizzle(BROADCAST, 2, 0)
offset:swizzle(SWAP, 8) offset:swizzle(REVERSE, 30 + 2)
:::

#### gds <a id="amdgpu_synid_gds"></a>

Specifies whether to use GDS or LDS memory (LDS is the default).

>   Syntax   Description
>   -------- -----------------
>   gds      Use GDS memory.

### EXP Modifiers

#### done <a id="amdgpu_synid_done"></a>

Specifies if this is the last export from the shader to the target. By
default, an *export* instruction does not finish an export sequence.

>   Syntax   Description
>   -------- --------------------------------------
>   done     Indicates the last export operation.

#### compr <a id="amdgpu_synid_compr"></a>

Indicates if the data is compressed (data is not compressed by default).

>   Syntax   Description
>   -------- ---------------------
>   compr    Data is compressed.

#### vm <a id="amdgpu_synid_vm"></a>

Specifies if the `exec<amdgpu_synid_exec>`{.interpreted-text role="ref"}
mask is valid for this *export* instruction (the mask is not valid by
default).

>   Syntax   Description
>   -------- -----------------------------------------------------------------------------------------------
>   vm       Set the flag indicating a valid `exec<amdgpu_synid_exec>`{.interpreted-text role="ref"} mask.

#### row\_en <a id="amdgpu_synid_row_en"></a>

Specifies whether to export one row or multiple rows of data.

>   Syntax    Description
>   --------- -----------------------------------------------
>   row\_en   Export multiple rows using row index from M0.

### FLAT Modifiers

#### offset12 <a id="amdgpu_synid_flat_offset12"></a>

Specifies an immediate unsigned 12-bit offset, in bytes. The default
value is 0.

>   Syntax             Description
>   ------------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset:{0..4095}   Specifies a 12-bit unsigned offset as a positive `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset:4095 offset:x-0xff
:::

#### offset13s <a id="amdgpu_synid_flat_offset13s"></a>

Specifies an immediate signed 13-bit offset, in bytes. The default value
is 0.

>   Syntax                 Description
>   ---------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset:{-4096..4095}   Specifies a 13-bit signed offset as an `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset:-4000 offset:0x10 offset:-x
:::

#### offset12s <a id="amdgpu_synid_flat_offset12s"></a>

Specifies an immediate signed 12-bit offset, in bytes. The default value
is 0.

>   Syntax                 Description
>   ---------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset:{-2048..2047}   Specifies a 12-bit signed offset as an `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset:-2000 offset:0x10 offset:-x+y
:::

#### offset11 <a id="amdgpu_synid_flat_offset11"></a>

Specifies an immediate unsigned 11-bit offset, in bytes. The default
value is 0.

>   Syntax             Description
>   ------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset:{0..2047}   Specifies an 11-bit unsigned offset as a positive `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset:2047 offset:x+0xff
:::

#### dlc

See a description `here<amdgpu_synid_dlc>`{.interpreted-text
role="ref"}.

#### glc

See a description `here<amdgpu_synid_glc>`{.interpreted-text
role="ref"}.

#### lds

See a description `here<amdgpu_synid_lds>`{.interpreted-text
role="ref"}.

#### slc

See a description `here<amdgpu_synid_slc>`{.interpreted-text
role="ref"}.

#### tfe

See a description `here<amdgpu_synid_tfe>`{.interpreted-text
role="ref"}.

#### nv

See a description `here<amdgpu_synid_nv>`{.interpreted-text role="ref"}.

#### sc0

See a description `here<amdgpu_synid_sc0>`{.interpreted-text
role="ref"}.

#### sc1

See a description `here<amdgpu_synid_sc1>`{.interpreted-text
role="ref"}.

#### nt

See a description `here<amdgpu_synid_nt>`{.interpreted-text role="ref"}.

### MIMG Modifiers

#### dmask <a id="amdgpu_synid_dmask"></a>

Specifies which channels (image components) are used by the operation.
By default, no channels are used.

> +---------------+-----------------------------------------------------+
> | Syntax        | Description                                         |
> +===============+=====================================================+
> | dmask:{0..15} | Specifies image channels as a positive              |
> |               | `integer numb                                       |
> |               | er <amdgpu_synid_integer_number>`{.interpreted-text |
> |               | role="ref"} or an                                   |
> |               | `absolute expression<a                              |
> |               | mdgpu_synid_absolute_expression>`{.interpreted-text |
> |               | role="ref"}.                                        |
> |               |                                                     |
> |               | Each bit corresponds to one of 4 image components   |
> |               | (RGBA).                                             |
> |               |                                                     |
> |               | If the specified bit value is 0, the image          |
> |               | component is not used, while value 1 means that the |
> |               | component is used.                                  |
> +---------------+-----------------------------------------------------+

This modifier has some limitations depending on the instruction kind:

>   Instruction Kind                                  Valid dmask Values
>   ------------------------------------------------- --------------------
>   32-bit atomic *cmpswap*                           0x3
>   32-bit atomic instructions except for *cmpswap*   0x1
>   64-bit atomic *cmpswap*                           0xF
>   64-bit atomic instructions except for *cmpswap*   0x3
>   *gather4*                                         0x1, 0x2, 0x4, 0x8
>   GFX11+ *msaa\_load*                               0x1, 0x2, 0x4, 0x8
>   Other instructions                                any value

Examples:

::: {.parsed-literal}
dmask:0xf dmask:0b1111 dmask:xz
:::

#### unorm <a id="amdgpu_synid_unorm"></a>

Specifies whether the address is normalized or not (the address is
normalized by default).

>   Syntax   Description
>   -------- -----------------------------------------
>   unorm    Force the address to be not normalized.

#### glc

See a description `here<amdgpu_synid_glc>`{.interpreted-text
role="ref"}.

#### slc

See a description `here<amdgpu_synid_slc>`{.interpreted-text
role="ref"}.

#### r128 <a id="amdgpu_synid_r128"></a>

Specifies texture resource size. The default size is 256 bits.

>   Syntax   Description
>   -------- -------------------------------------------
>   r128     Specifies 128 bits texture resource size.

::: {.warning}
::: {.title}
Warning
:::

Using this modifier shall decrease *rsrc* operand size from 8 to 4
dwords, but assembler does not currently support this feature.
:::

#### tfe

See a description `here<amdgpu_synid_tfe>`{.interpreted-text
role="ref"}.

#### lwe <a id="amdgpu_synid_lwe"></a>

Specifies LOD warning status (LOD warning is disabled by default).

>   Syntax   Description
>   -------- ----------------------
>   lwe      Enables LOD warning.

#### da <a id="amdgpu_synid_da"></a>

Specifies if an array index must be sent to TA. By default, the array
index is not sent.

>   Syntax   Description
>   -------- ----------------------------
>   da       Send an array index to TA.

#### d16 <a id="amdgpu_synid_d16"></a>

Specifies data size: 16 or 32 bits (32 bits by default).

> +--------+------------------------------------------------------------+
> | Syntax | Description                                                |
> +========+============================================================+
> | d16    | Enables 16-bits data mode.                                 |
> |        |                                                            |
> |        | On loads, convert data in memory to 16-bit format before   |
> |        | storing it in VGPRs.                                       |
> |        |                                                            |
> |        | For stores, convert 16-bit data in VGPRs to 32 bits before |
> |        | writing the values to memory.                              |
> |        |                                                            |
> |        | Note that GFX8.0 does not support data packing. Each       |
> |        | 16-bit data element occupies 1 VGPR.                       |
> |        |                                                            |
> |        | GFX8.1 and GFX9+ support data packing. Each pair of 16-bit |
> |        | data elements occupies 1 VGPR.                             |
> +--------+------------------------------------------------------------+

#### a16 <a id="amdgpu_synid_a16"></a>

Specifies the size of image address components: 16 or 32 bits (32 bits
by default).

>   Syntax   Description
>   -------- -------------------------------------------
>   a16      Enables 16-bits image address components.

#### dim <a id="amdgpu_synid_dim"></a>

Specifies surface dimension. This is a mandatory modifier. There is no
default value.

>   Syntax                Description
>   --------------------- ---------------------------------------------------------
>   dim:1D                One-dimensional image.
>   dim:2D                Two-dimensional image.
>   dim:3D                Three-dimensional image.
>   dim:CUBE              Cubemap array.
>   dim:1D\_ARRAY         One-dimensional image array.
>   dim:2D\_ARRAY         Two-dimensional image array.
>   dim:2D\_MSAA          Two-dimensional multi-sample auto-aliasing image.
>   dim:2D\_MSAA\_ARRAY   Two-dimensional multi-sample auto-aliasing image array.

The following table defines an alternative syntax which is supported for
compatibility with SP3 assembler:

>   Syntax                               Description
>   ------------------------------------ ---------------------------------------------------------
>   dim:SQ\_RSRC\_IMG\_1D                One-dimensional image.
>   dim:SQ\_RSRC\_IMG\_2D                Two-dimensional image.
>   dim:SQ\_RSRC\_IMG\_3D                Three-dimensional image.
>   dim:SQ\_RSRC\_IMG\_CUBE              Cubemap array.
>   dim:SQ\_RSRC\_IMG\_1D\_ARRAY         One-dimensional image array.
>   dim:SQ\_RSRC\_IMG\_2D\_ARRAY         Two-dimensional image array.
>   dim:SQ\_RSRC\_IMG\_2D\_MSAA          Two-dimensional multi-sample auto-aliasing image.
>   dim:SQ\_RSRC\_IMG\_2D\_MSAA\_ARRAY   Two-dimensional multi-sample auto-aliasing image array.

#### dlc

See a description `here<amdgpu_synid_dlc>`{.interpreted-text
role="ref"}.

### Miscellaneous Modifiers

#### dlc <a id="amdgpu_synid_dlc"></a>

Controls device level cache policy for memory operations. Used for
synchronization. When specified, forces operation to bypass device level
cache, making the operation device level coherent. By default,
instructions use device level cache.

>   Syntax   Description
>   -------- ----------------------------
>   dlc      Bypass device level cache.

#### glc <a id="amdgpu_synid_glc"></a>

For atomic opcodes, this modifier indicates that the instruction returns
the value from memory before the operation. For other opcodes, it is
used together with `slc<amdgpu_synid_slc>`{.interpreted-text role="ref"}
to specify cache policy.

The default value is off (0).

>   Syntax   Description
>   -------- -------------------
>   glc      Set glc bit to 1.

#### lds <a id="amdgpu_synid_lds"></a>

Specifies where to store the result: VGPRs or LDS (VGPRs by default).

>   Syntax   Description
>   -------- --------------------------
>   lds      Store the result in LDS.

#### nv <a id="amdgpu_synid_nv"></a>

Specifies if the instruction is operating on non-volatile memory. By
default, memory is volatile.

>   Syntax   Description
>   -------- -----------------------------------------------------------------
>   nv       Indicates that the instruction operates on non-volatile memory.

#### slc <a id="amdgpu_synid_slc"></a>

Controls behavior of L2 cache. The default value is off (0).

>   Syntax   Description
>   -------- -------------------
>   slc      Set slc bit to 1.

#### tfe <a id="amdgpu_synid_tfe"></a>

Controls access to partially resident textures. The default value is off
(0).

>   Syntax   Description
>   -------- -------------------
>   tfe      Set tfe bit to 1.

#### sc0 <a id="amdgpu_synid_sc0"></a>

For atomic opcodes, this modifier indicates that the instruction returns
the value from memory before the operation. For other opcodes, it is
used together with `sc1<amdgpu_synid_sc1>`{.interpreted-text role="ref"}
to specify cache policy.

>   Syntax   Description
>   -------- -------------------
>   sc0      Set sc0 bit to 1.

#### sc1 <a id="amdgpu_synid_sc1"></a>

This modifier is used together with
`sc0<amdgpu_synid_sc0>`{.interpreted-text role="ref"} to specify cache
policy.

>   Syntax   Description
>   -------- -------------------
>   sc1      Set sc1 bit to 1.

#### nt <a id="amdgpu_synid_nt"></a>

Indicates an operation with non-temporal data.

>   Syntax   Description
>   -------- ------------------
>   nt       Set nt bit to 1.

### MUBUF/MTBUF Modifiers

#### idxen <a id="amdgpu_synid_idxen"></a>

Specifies whether address components include an index. By default, the
index is not used.

May be used together with `offen<amdgpu_synid_offen>`{.interpreted-text
role="ref"}.

Cannot be used with `addr64<amdgpu_synid_addr64>`{.interpreted-text
role="ref"}.

>   Syntax   Description
>   -------- --------------------------------------
>   idxen    Address components include an index.

#### offen <a id="amdgpu_synid_offen"></a>

Specifies whether address components include an offset. By default, the
offset is not used.

May be used together with `idxen<amdgpu_synid_idxen>`{.interpreted-text
role="ref"}.

Cannot be used with `addr64<amdgpu_synid_addr64>`{.interpreted-text
role="ref"}.

>   Syntax   Description
>   -------- ---------------------------------------
>   offen    Address components include an offset.

#### addr64 <a id="amdgpu_synid_addr64"></a>

Specifies whether a 64-bit address is used. By default, no address is
used.

Cannot be used with `offen<amdgpu_synid_offen>`{.interpreted-text
role="ref"} and `idxen<amdgpu_synid_idxen>`{.interpreted-text
role="ref"} modifiers.

>   Syntax   Description
>   -------- ---------------------------
>   addr64   A 64-bit address is used.

#### offset12 <a id="amdgpu_synid_buf_offset12"></a>

Specifies an immediate unsigned 12-bit offset, in bytes. The default
value is 0.

>   Syntax              Description
>   ------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset:{0..0xFFF}   Specifies a 12-bit unsigned offset as a positive `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset:x+y offset:0x10
:::

#### glc

See a description `here<amdgpu_synid_glc>`{.interpreted-text
role="ref"}.

#### slc

See a description `here<amdgpu_synid_slc>`{.interpreted-text
role="ref"}.

#### lds

See a description `here<amdgpu_synid_lds>`{.interpreted-text
role="ref"}.

#### dlc

See a description `here<amdgpu_synid_dlc>`{.interpreted-text
role="ref"}.

#### tfe

See a description `here<amdgpu_synid_tfe>`{.interpreted-text
role="ref"}.

#### format[]<a id="amdgpu_synid_fmt"></a> <a id="amdgpu_synid_format"></a>

Specifies data and numeric formats used by the operation. The default
numeric format is BUF\_NUM\_FORMAT\_UNORM. The default data format is
BUF\_DATA\_FORMAT\_8.

>   Syntax                                          Description
>   ----------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   format:{0..127}                                 Use a format specified as either an `integer number<amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.
>   format:\[\<data format\>\]                      Use the specified data format and default numeric format.
>   format:\[\<numeric format\>\]                   Use the specified numeric format and default data format.
>   format:\[\<data format\>,\<numeric format\>\]   Use the specified data and numeric formats.
>   format:\[\<numeric format\>,\<data format\>\]   Use the specified data and numeric formats.

::: <a id="amdgpu_synid_format_data"></a>
Supported data formats are defined in the following table:
:::

>   Syntax                                                                                                                                                                                                                                                                                                                                                                                                                                       Note
>   -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- --------------------
>   BUF\_DATA\_FORMAT\_INVALID                                                                                                                                                                                                                                                                                                                                                                                                                   
>   BUF\_DATA\_FORMAT\_8 BUF\_DATA\_FORMAT\_16 BUF\_DATA\_FORMAT\_8\_8 BUF\_DATA\_FORMAT\_32 BUF\_DATA\_FORMAT\_16\_16 BUF\_DATA\_FORMAT\_10\_11\_11 BUF\_DATA\_FORMAT\_11\_11\_10 BUF\_DATA\_FORMAT\_10\_10\_10\_2 BUF\_DATA\_FORMAT\_2\_10\_10\_10 BUF\_DATA\_FORMAT\_8\_8\_8\_8 BUF\_DATA\_FORMAT\_32\_32 BUF\_DATA\_FORMAT\_16\_16\_16\_16 BUF\_DATA\_FORMAT\_32\_32\_32 BUF\_DATA\_FORMAT\_32\_32\_32\_32 BUF\_DATA\_FORMAT\_RESERVED\_15   The default value.

::: <a id="amdgpu_synid_format_num"></a>
Supported numeric formats are defined below:
:::

>   Syntax                                                                                                                                              Note
>   --------------------------------------------------------------------------------------------------------------------------------------------------- ---------------------
>   BUF\_NUM\_FORMAT\_UNORM BUF\_NUM\_FORMAT\_SNORM BUF\_NUM\_FORMAT\_USCALED BUF\_NUM\_FORMAT\_SSCALED BUF\_NUM\_FORMAT\_UINT BUF\_NUM\_FORMAT\_SINT   The default value.
>   BUF\_NUM\_FORMAT\_SNORM\_OGL                                                                                                                        GFX7 only.
>   BUF\_NUM\_FORMAT\_RESERVED\_6 BUF\_NUM\_FORMAT\_FLOAT                                                                                               GFX8 and GFX9 only.

Examples:

::: {.parsed-literal}
format:0 format:127 format:\[BUF\_DATA\_FORMAT\_16\]
format:\[BUF\_DATA\_FORMAT\_16,BUF\_NUM\_FORMAT\_SSCALED\]
format:\[BUF\_NUM\_FORMAT\_FLOAT\]
:::

#### ufmt <a id="amdgpu_synid_ufmt"></a>

Specifies a unified format used by the operation. The default format is
BUF\_FMT\_8\_UNORM.

>   Syntax                          Description
>   ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   format:{0..127}                 Use a unified format specified as either an `integer number<amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}. Note that unified format numbers are incompatible with format numbers used for pre-GFX10 ISA.
>   format:\[\<unified format\>\]   Use the specified unified format.

Unified format is a replacement for
`data<amdgpu_synid_format_data>`{.interpreted-text role="ref"} and
`numeric<amdgpu_synid_format_num>`{.interpreted-text role="ref"}
formats. For compatibility with older ISA,
`the syntax with data and numeric formats<amdgpu_synid_fmt>`{.interpreted-text
role="ref"} is still accepted provided that the combination of formats
can be mapped to a unified format.

Supported unified formats and equivalent combinations of data and
numeric formats are defined below:

> +-----------------+-----------------+-----------------+------------+
> | Unified Format  | Equivalent Data | Equivalent      | Note       |
> | Syntax          | Format          | Numeric Format  |            |
> +=================+=================+=================+============+
> | BU              | BUF\_DATA\_     | BUF\_NUM        |            |
> | F\_FMT\_INVALID | FORMAT\_INVALID | \_FORMAT\_UNORM |            |
> |                 |                 |                 |            |
> | BUF             | BUF\_           | BUF\_NUM        |            |
> | \_FMT\_8\_UNORM | DATA\_FORMAT\_8 | \_FORMAT\_UNORM |            |
> | BUF             | BUF\_           | BUF\_NUM        |            |
> | \_FMT\_8\_SNORM | DATA\_FORMAT\_8 | \_FORMAT\_SNORM |            |
> | BUF\_           | BUF\_           | BUF\_NUM\_      |            |
> | FMT\_8\_USCALED | DATA\_FORMAT\_8 | FORMAT\_USCALED |            |
> | BUF\_           | BUF\_           | BUF\_NUM\_      |            |
> | FMT\_8\_SSCALED | DATA\_FORMAT\_8 | FORMAT\_SSCALED |            |
> | BU              | BUF\_           | BUF\_NU         |            |
> | F\_FMT\_8\_UINT | DATA\_FORMAT\_8 | M\_FORMAT\_UINT |            |
> | BU              | BUF\_           | BUF\_NU         |            |
> | F\_FMT\_8\_SINT | DATA\_FORMAT\_8 | M\_FORMAT\_SINT |            |
> |                 |                 |                 |            |
> | BUF\            | BUF\_D          | BUF\_NUM        |            |
> | _FMT\_16\_UNORM | ATA\_FORMAT\_16 | \_FORMAT\_UNORM |            |
> | BUF\            | BUF\_D          | BUF\_NUM        |            |
> | _FMT\_16\_SNORM | ATA\_FORMAT\_16 | \_FORMAT\_SNORM |            |
> | BUF\_F          | BUF\_D          | BUF\_NUM\_      |            |
> | MT\_16\_USCALED | ATA\_FORMAT\_16 | FORMAT\_USCALED |            |
> | BUF\_F          | BUF\_D          | BUF\_NUM\_      |            |
> | MT\_16\_SSCALED | ATA\_FORMAT\_16 | FORMAT\_SSCALED |            |
> | BUF             | BUF\_D          | BUF\_NU         |            |
> | \_FMT\_16\_UINT | ATA\_FORMAT\_16 | M\_FORMAT\_UINT |            |
> | BUF             | BUF\_D          | BUF\_NU         |            |
> | \_FMT\_16\_SINT | ATA\_FORMAT\_16 | M\_FORMAT\_SINT |            |
> | BUF\            | BUF\_D          | BUF\_NUM        |            |
> | _FMT\_16\_FLOAT | ATA\_FORMAT\_16 | \_FORMAT\_FLOAT |            |
> |                 |                 |                 |            |
> | BUF\_F          | BUF\_DAT        | BUF\_NUM        |            |
> | MT\_8\_8\_UNORM | A\_FORMAT\_8\_8 | \_FORMAT\_UNORM |            |
> | BUF\_F          | BUF\_DAT        | BUF\_NUM        |            |
> | MT\_8\_8\_SNORM | A\_FORMAT\_8\_8 | \_FORMAT\_SNORM |            |
> | BUF\_FMT        | BUF\_DAT        | BUF\_NUM\_      |            |
> | \_8\_8\_USCALED | A\_FORMAT\_8\_8 | FORMAT\_USCALED |            |
> | BUF\_FMT        | BUF\_DAT        | BUF\_NUM\_      |            |
> | \_8\_8\_SSCALED | A\_FORMAT\_8\_8 | FORMAT\_SSCALED |            |
> | BUF\_           | BUF\_DAT        | BUF\_NU         |            |
> | FMT\_8\_8\_UINT | A\_FORMAT\_8\_8 | M\_FORMAT\_UINT |            |
> | BUF\_           | BUF\_DAT        | BUF\_NU         |            |
> | FMT\_8\_8\_SINT | A\_FORMAT\_8\_8 | M\_FORMAT\_SINT |            |
> |                 |                 |                 |            |
> | BUF             | BUF\_D          | BUF\_NU         |            |
> | \_FMT\_32\_UINT | ATA\_FORMAT\_32 | M\_FORMAT\_UINT |            |
> | BUF             | BUF\_D          | BUF\_NU         |            |
> | \_FMT\_32\_SINT | ATA\_FORMAT\_32 | M\_FORMAT\_SINT |            |
> | BUF\            | BUF\_D          | BUF\_NUM        |            |
> | _FMT\_32\_FLOAT | ATA\_FORMAT\_32 | \_FORMAT\_FLOAT |            |
> |                 |                 |                 |            |
> | BUF\_FMT        | BUF\_DATA\      | BUF\_NUM        |            |
> | \_16\_16\_UNORM | _FORMAT\_16\_16 | \_FORMAT\_UNORM |            |
> | BUF\_FMT        | BUF\_DATA\      | BUF\_NUM        |            |
> | \_16\_16\_SNORM | _FORMAT\_16\_16 | \_FORMAT\_SNORM |            |
> | BUF\_FMT\_      | BUF\_DATA\      | BUF\_NUM\_      |            |
> | 16\_16\_USCALED | _FORMAT\_16\_16 | FORMAT\_USCALED |            |
> | BUF\_FMT\_      | BUF\_DATA\      | BUF\_NUM\_      |            |
> | 16\_16\_SSCALED | _FORMAT\_16\_16 | FORMAT\_SSCALED |            |
> | BUF\_FM         | BUF\_DATA\      | BUF\_NU         |            |
> | T\_16\_16\_UINT | _FORMAT\_16\_16 | M\_FORMAT\_UINT |            |
> | BUF\_FM         | BUF\_DATA\      | BUF\_NU         |            |
> | T\_16\_16\_SINT | _FORMAT\_16\_16 | M\_FORMAT\_SINT |            |
> | BUF\_FMT        | BUF\_DATA\      | BUF\_NUM        |            |
> | \_16\_16\_FLOAT | _FORMAT\_16\_16 | \_FORMAT\_FLOAT |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_10    | BUF\_DATA\_FOR  | BUF\_NUM        | GFX10 only |
> | \_11\_11\_UNORM | MAT\_10\_11\_11 | \_FORMAT\_UNORM |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_10    | BUF\_DATA\_FOR  | BUF\_NUM        | GFX10 only |
> | \_11\_11\_SNORM | MAT\_10\_11\_11 | \_FORMAT\_SNORM |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_10\_  | BUF\_DATA\_FOR  | BUF\_NUM\_      | GFX10 only |
> | 11\_11\_USCALED | MAT\_10\_11\_11 | FORMAT\_USCALED |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_10\_  | BUF\_DATA\_FOR  | BUF\_NUM\_      | GFX10 only |
> | 11\_11\_SSCALED | MAT\_10\_11\_11 | FORMAT\_SSCALED |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_1     | BUF\_DATA\_FOR  | BUF\_NU         | GFX10 only |
> | 0\_11\_11\_UINT | MAT\_10\_11\_11 | M\_FORMAT\_UINT |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_1     | BUF\_DATA\_FOR  | BUF\_NU         | GFX10 only |
> | 0\_11\_11\_SINT | MAT\_10\_11\_11 | M\_FORMAT\_SINT |            |
> | BUF\_FMT\_10    | BUF\_DATA\_FOR  | BUF\_NUM        |            |
> | \_11\_11\_FLOAT | MAT\_10\_11\_11 | \_FORMAT\_FLOAT |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_11    | BUF\_DATA\_FOR  | BUF\_NUM        | GFX10 only |
> | \_11\_10\_UNORM | MAT\_11\_11\_10 | \_FORMAT\_UNORM |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_11    | BUF\_DATA\_FOR  | BUF\_NUM        | GFX10 only |
> | \_11\_10\_SNORM | MAT\_11\_11\_10 | \_FORMAT\_SNORM |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_11\_  | BUF\_DATA\_FOR  | BUF\_NUM\_      | GFX10 only |
> | 11\_10\_USCALED | MAT\_11\_11\_10 | FORMAT\_USCALED |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_11\_  | BUF\_DATA\_FOR  | BUF\_NUM\_      | GFX10 only |
> | 11\_10\_SSCALED | MAT\_11\_11\_10 | FORMAT\_SSCALED |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_1     | BUF\_DATA\_FOR  | BUF\_NU         | GFX10 only |
> | 1\_11\_10\_UINT | MAT\_11\_11\_10 | M\_FORMAT\_UINT |            |
> +-----------------+-----------------+-----------------+------------+
> | BUF\_FMT\_1     | BUF\_DATA\_FOR  | BUF\_NU         | GFX10 only |
> | 1\_11\_10\_SINT | MAT\_11\_11\_10 | M\_FORMAT\_SINT |            |
> | BUF\_FMT\_11    | BUF\_DATA\_FOR  | BUF\_NUM        |            |
> | \_11\_10\_FLOAT | MAT\_11\_11\_10 | \_FORMAT\_FLOAT |            |
> |                 |                 |                 |            |
> | BUF\_FMT\_10\_1 | BU              | BUF\_NUM        |            |
> | 0\_10\_2\_UNORM | F\_DATA\_FORMAT | \_FORMAT\_UNORM |            |
> | BUF\_FMT\_10\_1 | \_10\_10\_10\_2 | BUF\_NUM        |            |
> | 0\_10\_2\_SNORM | BU              | \_FORMAT\_SNORM |            |
> |                 | F\_DATA\_FORMAT |                 |            |
> |                 | \_10\_10\_10\_2 |                 |            |
> +-----------------+-----------------+-----------------+------------+
> | BU              | BU              | BUF\_NUM\_      | GFX10 only |
> | F\_FMT\_10\_10\ | F\_DATA\_FORMAT | FORMAT\_USCALED |            |
> | _10\_2\_USCALED | \_10\_10\_10\_2 |                 |            |
> +-----------------+-----------------+-----------------+------------+
> | BU              | BU              | BUF\_NUM\_      | GFX10 only |
> | F\_FMT\_10\_10\ | F\_DATA\_FORMAT | FORMAT\_SSCALED |            |
> | _10\_2\_SSCALED | \_10\_10\_10\_2 | BUF\_NU         |            |
> | BUF\_FMT\_10\_  | BU              | M\_FORMAT\_UINT |            |
> | 10\_10\_2\_UINT | F\_DATA\_FORMAT | BUF\_NU         |            |
> | BUF\_FMT\_10\_  | \_10\_10\_10\_2 | M\_FORMAT\_SINT |            |
> | 10\_10\_2\_SINT | BU              |                 |            |
> |                 | F\_DATA\_FORMAT | BUF\_NUM        |            |
> | BUF\_FMT\_2\_10 | \_10\_10\_10\_2 | \_FORMAT\_UNORM |            |
> | \_10\_10\_UNORM |                 | BUF\_NUM        |            |
> | BUF\_FMT\_2\_10 | BU              | \_FORMAT\_SNORM |            |
> | \_10\_10\_SNORM | F\_DATA\_FORMAT | BUF\_NUM\_      |            |
> | BU              | \_2\_10\_10\_10 | FORMAT\_USCALED |            |
> | F\_FMT\_2\_10\_ | BU              | BUF\_NUM\_      |            |
> | 10\_10\_USCALED | F\_DATA\_FORMAT | FORMAT\_SSCALED |            |
> | BU              | \_2\_10\_10\_10 | BUF\_NU         |            |
> | F\_FMT\_2\_10\_ | BU              | M\_FORMAT\_UINT |            |
> | 10\_10\_SSCALED | F\_DATA\_FORMAT | BUF\_NU         |            |
> | BUF\_FMT\_2\_1  | \_2\_10\_10\_10 | M\_FORMAT\_SINT |            |
> | 0\_10\_10\_UINT | BU              |                 |            |
> | BUF\_FMT\_2\_1  | F\_DATA\_FORMAT | BUF\_NUM        |            |
> | 0\_10\_10\_SINT | \_2\_10\_10\_10 | \_FORMAT\_UNORM |            |
> |                 | BU              | BUF\_NUM        |            |
> | BUF\_FMT\_8\    | F\_DATA\_FORMAT | \_FORMAT\_SNORM |            |
> | _8\_8\_8\_UNORM | \_2\_10\_10\_10 | BUF\_NUM\_      |            |
> | BUF\_FMT\_8\    | BU              | FORMAT\_USCALED |            |
> | _8\_8\_8\_SNORM | F\_DATA\_FORMAT | BUF\_NUM\_      |            |
> | BUF\_FMT\_8\_8  | \_2\_10\_10\_10 | FORMAT\_SSCALED |            |
> | \_8\_8\_USCALED |                 | BUF\_NU         |            |
> | BUF\_FMT\_8\_8  | BUF\_DATA\_FOR  | M\_FORMAT\_UINT |            |
> | \_8\_8\_SSCALED | MAT\_8\_8\_8\_8 | BUF\_NU         |            |
> | BUF\_FMT\_8     | BUF\_DATA\_FOR  | M\_FORMAT\_SINT |            |
> | \_8\_8\_8\_UINT | MAT\_8\_8\_8\_8 |                 |            |
> | BUF\_FMT\_8     | BUF\_DATA\_FOR  | BUF\_NU         |            |
> | \_8\_8\_8\_SINT | MAT\_8\_8\_8\_8 | M\_FORMAT\_UINT |            |
> |                 | BUF\_DATA\_FOR  | BUF\_NU         |            |
> | BUF\_FM         | MAT\_8\_8\_8\_8 | M\_FORMAT\_SINT |            |
> | T\_32\_32\_UINT | BUF\_DATA\_FOR  | BUF\_NUM        |            |
> | BUF\_FM         | MAT\_8\_8\_8\_8 | \_FORMAT\_FLOAT |            |
> | T\_32\_32\_SINT | BUF\_DATA\_FOR  |                 |            |
> | BUF\_FMT        | MAT\_8\_8\_8\_8 | BUF\_NUM        |            |
> | \_32\_32\_FLOAT |                 | \_FORMAT\_UNORM |            |
> |                 | BUF\_DATA\      | BUF\_NUM        |            |
> | B               | _FORMAT\_32\_32 | \_FORMAT\_SNORM |            |
> | UF\_FMT\_16\_16 | BUF\_DATA\      | BUF\_NUM\_      |            |
> | \_16\_16\_UNORM | _FORMAT\_32\_32 | FORMAT\_USCALED |            |
> | B               | BUF\_DATA\      | BUF\_NUM\_      |            |
> | UF\_FMT\_16\_16 | _FORMAT\_32\_32 | FORMAT\_SSCALED |            |
> | \_16\_16\_SNORM |                 | BUF\_NU         |            |
> | BUF             | BUF             | M\_FORMAT\_UINT |            |
> | \_FMT\_16\_16\_ | \_DATA\_FORMAT\ | BUF\_NU         |            |
> | 16\_16\_USCALED | _16\_16\_16\_16 | M\_FORMAT\_SINT |            |
> | BUF             | BUF             | BUF\_NUM        |            |
> | \_FMT\_16\_16\_ | \_DATA\_FORMAT\ | \_FORMAT\_FLOAT |            |
> | 16\_16\_SSCALED | _16\_16\_16\_16 |                 |            |
> | BUF\_FMT\_16\_1 | BUF             | BUF\_NU         |            |
> | 6\_16\_16\_UINT | \_DATA\_FORMAT\ | M\_FORMAT\_UINT |            |
> | BUF\_FMT\_16\_1 | _16\_16\_16\_16 | BUF\_NU         |            |
> | 6\_16\_16\_SINT | BUF             | M\_FORMAT\_SINT |            |
> | B               | \_DATA\_FORMAT\ | BUF\_NUM        |            |
> | UF\_FMT\_16\_16 | _16\_16\_16\_16 | \_FORMAT\_FLOAT |            |
> | \_16\_16\_FLOAT | BUF             | BUF\_NU         |            |
> |                 | \_DATA\_FORMAT\ | M\_FORMAT\_UINT |            |
> | BUF\_FMT\_3     | _16\_16\_16\_16 | BUF\_NU         |            |
> | 2\_32\_32\_UINT | BUF             | M\_FORMAT\_SINT |            |
> | BUF\_FMT\_3     | \_DATA\_FORMAT\ | BUF\_NUM        |            |
> | 2\_32\_32\_SINT | _16\_16\_16\_16 | \_FORMAT\_FLOAT |            |
> | BUF\_FMT\_32    | BUF             |                 |            |
> | \_32\_32\_FLOAT | \_DATA\_FORMAT\ |                 |            |
> | BUF\_FMT\_32\_3 | _16\_16\_16\_16 |                 |            |
> | 2\_32\_32\_UINT |                 |                 |            |
> | BUF\_FMT\_32\_3 | BUF\_DATA\_FOR  |                 |            |
> | 2\_32\_32\_SINT | MAT\_32\_32\_32 |                 |            |
> | B               | BUF\_DATA\_FOR  |                 |            |
> | UF\_FMT\_32\_32 | MAT\_32\_32\_32 |                 |            |
> | \_32\_32\_FLOAT | BUF\_DATA\_FOR  |                 |            |
> |                 | MAT\_32\_32\_32 |                 |            |
> |                 | BUF             |                 |            |
> |                 | \_DATA\_FORMAT\ |                 |            |
> |                 | _32\_32\_32\_32 |                 |            |
> |                 | BUF             |                 |            |
> |                 | \_DATA\_FORMAT\ |                 |            |
> |                 | _32\_32\_32\_32 |                 |            |
> |                 | BUF             |                 |            |
> |                 | \_DATA\_FORMAT\ |                 |            |
> |                 | _32\_32\_32\_32 |                 |            |
> +-----------------+-----------------+-----------------+------------+

Examples:

::: {.parsed-literal}
format:0 format:\[BUF\_FMT\_32\_UINT\]
:::

### SMRD/SMEM Modifiers

#### glc

See a description `here<amdgpu_synid_glc>`{.interpreted-text
role="ref"}.

#### nv

See a description `here<amdgpu_synid_nv>`{.interpreted-text role="ref"}.

#### dlc

See a description `here<amdgpu_synid_dlc>`{.interpreted-text
role="ref"}.

#### offset20u <a id="amdgpu_synid_smem_offset20u"></a>

Specifies an unsigned 20-bit offset, in bytes. The default value is 0.

>   Syntax                Description
>   --------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset:{0..0xFFFFF}   Specifies an offset as a positive `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset:1 offset:0xfffff offset:x-y
:::

#### offset21s <a id="amdgpu_synid_smem_offset21s"></a>

Specifies a signed 21-bit offset, in bytes. The default value is 0.

>   Syntax                        Description
>   ----------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset:{-0x100000..0xFFFFF}   Specifies an offset as an `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset:-1 offset:0xfffff offset:-x
:::

#### offset24s <a id="amdgpu_synid_smem_offset24s"></a>

Specifies a signed 24-bit offset, in bytes. The default value is 0.

>   Syntax                          Description
>   ------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   offset:{-0x1000000..0xFFFFFF}   Specifies an offset as an `integer number <amdgpu_synid_integer_number>`{.interpreted-text role="ref"} or an `absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text role="ref"}.

Examples:

::: {.parsed-literal}
offset:-1 offset:0xfffff offset:-x
:::

#### th <a id="amdgpu_synid_th"></a>

Specifies temporal hint of memory operation.

>   Syntax                           Description
>   -------------------------------- -------------------------------------------------------------
>   [TH](#th){LOAD\|STORE}\_RT       Regular
>   [TH](#th){LOAD\|STORE}\_NT       Non-temporal
>   [TH](#th){LOAD\|STORE}\_HT       High-temporal
>   [TH](#th){LOAD\|STORE}\_LU       Last use. Not available in SYS scope.
>   [TH](#th){LOAD\|STORE}\_WB       Regular (CU, SE); High-temporal with write-back (MALL)
>   [TH](#th){LOAD\|STORE}\_NT\_RT   Non-temporal (CU, SE); Regular (MALL)
>   [TH](#th){LOAD\|STORE}\_RT\_NT   Regular (CU, SE); Non-temporal (MALL)
>   [TH](#th){LOAD\|STORE}\_NT\_HT   Non-temporal (CU, SE); High-temporal (MALL)
>   [TH](#th){LOAD\|STORE}\_NT\_WB   Non-temporal (CU, SE); High-temporal with write-back (MALL)
>   [TH](#th){LOAD\|STORE}\_BYPASS   Available for SYS scope only.
>   TH\_ATOMIC\_RT                   Regular
>   TH\_ATOMIC\_RT\_RETURN           Regular. For atomic instructions that return values.
>   TH\_ATOMIC\_NT                   Non-temporal
>   TH\_ATOMIC\_NT\_RETURN           Non-temporal. For atomic instructions that return values.
>   TH\_ATOMIC\_CASCADE\_RT          Cascading atomic; Regular.
>   TH\_ATOMIC\_CASCADE\_NT          Cascading atomic; Non-temporal.

#### scope <a id="amdgpu_synid_scope"></a>

Specifies scope of memory operation.

>   Syntax       Description
>   ------------ -----------------------------------
>   SCOPE\_CU    Coherency within a Compute Unit.
>   SCOPE\_SE    Coherency within a Shader Engine.
>   SCOPE\_DEV   Coherency within a single device.
>   SCOPE\_SYS   Coherency across the full system.

### VINTRP/VINTERP/LDSDIR Modifiers

#### high <a id="amdgpu_synid_high"></a>

Specifies which half of the LDS word to use. Low half of LDS word is
used by default.

>   Syntax   Description
>   -------- --------------------------------
>   high     Use the high half of LDS word.

#### neg

See a description `here<amdgpu_synid_neg>`{.interpreted-text
role="ref"}.

#### wait\_exp <a id="amdgpu_synid_wait_exp"></a>

Specifies a wait on the EXP counter before issuing the current
instruction. The counter must be less than or equal to this value before
the instruction is issued. If set to 7, no wait is performed.

The default value is zero. This is a safe value, but it may be
suboptimal.

>   Syntax             Description
>   ------------------ ------------------------------------------------------------------------
>   wait\_exp:{0..7}   An additional wait on the EXP counter before issuing this instruction.

#### wait\_va\_vdst <a id="amdgpu_synid_wait_va_vdst"></a>

Manually specify a wait on the VA\_VDST counter before issuing this
instruction. VA\_VDST must be less than or equal to this value before
the instruction is issued. If set to 15, no wait is performed.

If unspecified the current default is zero. This is a safe value but may
have poor performance characteristics.

This modifier is a shorthand for the WAR hazard where VALU reads a VGPR
that is written by a parameter load. Since there is no VA\_VSRC counter
we must use VA\_VDST as a proxy to detect when the VALU instruction has
completed:

Examples:

::: {.parsed-literal}
v\_mov\_b32 v1, v0 ds\_param\_load v0, . . . wait\_va\_vdst:0
:::

#### wait\_vdst <a id="amdgpu_synid_wait_vdst"></a>

Specifies a wait on the VA\_VDST counter before issuing the current
instruction. The counter must be less than or equal to this value before
the instruction is issued. If set to 15, no wait is performed.

The default value is zero. This is a safe value, but it may be
suboptimal.

>   Syntax               Description
>   -------------------- -----------------------------------------------------------------------------
>   wait\_vdst:{0..15}   An additional wait on the VA\_VDST counter before issuing this instruction.

#### wait\_vm\_vsrc <a id="amdgpu_synid_wait_vm_vsrc"></a>

Manually specify a wait on the VM\_VSRC counter before issuing this
instruction. VM\_VSRC must be less than or equal to this value before
the instruction is issued. If set to 1, no wait is performed.

If unspecified the current default is zero. This is a safe value but may
have poor performance characteristics.

This modifier is a shorthand for the WAR hazard where VMEM reads a VGPR
that is written by a parameter load.

Examples:

::: {.parsed-literal}
buffer\_load\_b32 v1, v0, s0, 0 ds\_param\_load v0, . . .
wait\_vm\_vsrc:0
:::

### DPP8 Modifiers

#### dpp8\_sel <a id="amdgpu_synid_dpp8_sel"></a>

Selects which lanes to pull data from, within a group of 8 lanes. This
is a mandatory modifier. There is no default value.

The *dpp8\_sel* modifier must specify exactly 8 values. The first value
selects which lane to read from to supply data into lane 0. The second
value controls lane 1 and so on.

Each value may be specified as either an
`integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

>   Syntax                                                             Description
>   ------------------------------------------------------------------ ----------------------------
>   dpp8:\[{0..7},{0..7},{0..7},{0..7},{0..7},{0..7},{0..7},{0..7}\]   Select lanes to read from.

Examples:

::: {.parsed-literal}
dpp8:\[7,6,5,4,3,2,1,0\] dpp8:\[0,1,0,1,0,1,0,1\]
:::

#### fi <a id="amdgpu_synid_fi8"></a>

Controls interaction with inactive lanes for *dpp8* instructions. The
default value is zero.

Note: *inactive* lanes are those whose
`exec<amdgpu_synid_exec>`{.interpreted-text role="ref"} mask bit is
zero.

>   Syntax   Description
>   -------- -----------------------------------------------------
>   fi:0     Fetch zero when accessing data from inactive lanes.
>   fi:1     Fetch pre-existing values from inactive lanes.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

### DPP Modifiers

#### dpp\_ctrl <a id="amdgpu_synid_dpp_ctrl"></a>

Specifies how data is shared between threads. This is a mandatory
modifier. There is no default value.

Note: the lanes of a wavefront are organized in four *rows* and four
*banks*.

>   Syntax                                       Description
>   -------------------------------------------- --------------------------------------------------------
>   quad\_perm:\[{0..3},{0..3},{0..3},{0..3}\]   Full permute of 4 threads.
>   row\_mirror                                  Mirror threads within row.
>   row\_half\_mirror                            Mirror threads within 1/2 row (8 threads).
>   row\_bcast:15                                Broadcast the 15th thread of each row to the next row.
>   row\_bcast:31                                Broadcast thread 31 to rows 2 and 3.
>   wave\_shl:1                                  Wavefront left shift by 1 thread.
>   wave\_rol:1                                  Wavefront left rotate by 1 thread.
>   wave\_shr:1                                  Wavefront right shift by 1 thread.
>   wave\_ror:1                                  Wavefront right rotate by 1 thread.
>   row\_shl:{1..15}                             Row shift left by 1-15 threads.
>   row\_shr:{1..15}                             Row shift right by 1-15 threads.
>   row\_ror:{1..15}                             Row rotate right by 1-15 threads.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
quad\_perm:\[0, 1, 2, 3\] row\_shl:3
:::

#### dpp16\_ctrl <a id="amdgpu_synid_dpp16_ctrl"></a>

Specifies how data is shared between threads. This is a mandatory
modifier. There is no default value.

Note: the lanes of a wavefront are organized in four *rows* and four
*banks*. (There are only two rows in *wave32* mode.)

>   Syntax                                       Description
>   -------------------------------------------- ----------------------------------------------------------------------
>   quad\_perm:\[{0..3},{0..3},{0..3},{0..3}\]   Full permute of 4 threads.
>   row\_mirror                                  Mirror threads within row.
>   row\_half\_mirror                            Mirror threads within 1/2 row (8 threads).
>   row\_share:{0..15}                           Share the value from the specified lane with other lanes in the row.
>   row\_xmask:{0..15}                           Fetch from XOR(\<current lane id\>,\<specified lane id\>).
>   row\_shl:{1..15}                             Row shift left by 1-15 threads.
>   row\_shr:{1..15}                             Row shift right by 1-15 threads.
>   row\_ror:{1..15}                             Row rotate right by 1-15 threads.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
quad\_perm:\[0, 1, 2, 3\] row\_shl:3
:::

#### dpp32\_ctrl <a id="amdgpu_synid_dpp32_ctrl"></a>

Specifies how data is shared between threads. This is a mandatory
modifier. There is no default value.

Note: the lanes of a wavefront are organized in four *rows* and four
*banks*.

>   Syntax                                       Description
>   -------------------------------------------- --------------------------------------------------------
>   quad\_perm:\[{0..3},{0..3},{0..3},{0..3}\]   Full permute of 4 threads.
>   row\_mirror                                  Mirror threads within row.
>   row\_half\_mirror                            Mirror threads within 1/2 row (8 threads).
>   row\_bcast:15                                Broadcast the 15th thread of each row to the next row.
>   row\_bcast:31                                Broadcast thread 31 to rows 2 and 3.
>   wave\_shl:1                                  Wavefront left shift by 1 thread.
>   wave\_rol:1                                  Wavefront left rotate by 1 thread.
>   wave\_shr:1                                  Wavefront right shift by 1 thread.
>   wave\_ror:1                                  Wavefront right rotate by 1 thread.
>   row\_shl:{1..15}                             Row shift left by 1-15 threads.
>   row\_shr:{1..15}                             Row shift right by 1-15 threads.
>   row\_ror:{1..15}                             Row rotate right by 1-15 threads.
>   row\_newbcast:{1..15}                        Broadcast a thread within a row to the whole row.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
quad\_perm:\[0, 1, 2, 3\] row\_shl:3
:::

#### dpp64\_ctrl <a id="amdgpu_synid_dpp64_ctrl"></a>

Specifies how data is shared between threads. This is a mandatory
modifier. There is no default value.

Note: the lanes of a wavefront are organized in four *rows* and four
*banks*.

>   Syntax                  Description
>   ----------------------- ---------------------------------------------------
>   row\_newbcast:{1..15}   Broadcast a thread within a row to the whole row.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
row\_newbcast:3
:::

#### row\_mask <a id="amdgpu_synid_row_mask"></a>

Controls which rows are enabled for data sharing. By default, all rows
are enabled.

Note: the lanes of a wavefront are organized in four *rows* and four
*banks*. (There are only two rows in *wave32* mode.)

> +-------------------+-------------------------------------------------+
> | Syntax            | Description                                     |
> +===================+=================================================+
> | row\_mask:{0..15} | Specifies a *row mask* as a positive            |
> |                   | `integer number <                               |
> |                   | amdgpu_synid_integer_number>`{.interpreted-text |
> |                   | role="ref"} or an                               |
> |                   | `absolute expression<amdgp                      |
> |                   | u_synid_absolute_expression>`{.interpreted-text |
> |                   | role="ref"}.                                    |
> |                   |                                                 |
> |                   | Each of the 4 bits in the mask controls one row |
> |                   | (0 - disabled, 1 - enabled).                    |
> |                   |                                                 |
> |                   | In *wave32* mode, the values shall be limited   |
> |                   | to {0..7}.                                      |
> +-------------------+-------------------------------------------------+

Examples:

::: {.parsed-literal}
row\_mask:0xf row\_mask:0b1010 row\_mask:x\|y
:::

#### bank\_mask <a id="amdgpu_synid_bank_mask"></a>

Controls which banks are enabled for data sharing. By default, all banks
are enabled.

Note: the lanes of a wavefront are organized in four *rows* and four
*banks*. (There are only two rows in *wave32* mode.)

> +--------------------+------------------------------------------------+
> | Syntax             | Description                                    |
> +====================+================================================+
> | bank\_mask:{0..15} | Specifies a *bank mask* as a positive          |
> |                    | `integer number <a                             |
> |                    | mdgpu_synid_integer_number>`{.interpreted-text |
> |                    | role="ref"} or an                              |
> |                    | `absolute expression<amdgpu                    |
> |                    | _synid_absolute_expression>`{.interpreted-text |
> |                    | role="ref"}.                                   |
> |                    |                                                |
> |                    | Each of the 4 bits in the mask controls one    |
> |                    | bank (0 - disabled, 1 - enabled).              |
> +--------------------+------------------------------------------------+

Examples:

::: {.parsed-literal}
bank\_mask:0x3 bank\_mask:0b0011 bank\_mask:x&y
:::

#### bound\_ctrl <a id="amdgpu_synid_bound_ctrl"></a>

Controls data sharing when accessing an invalid lane. By default, data
sharing with invalid lanes is disabled.

> +------------------------+--------------------------------------------+
> | Syntax                 | Description                                |
> +========================+============================================+
> | bound\_ctrl:1          | Enables data sharing with invalid lanes.   |
> |                        |                                            |
> |                        | Accessing data from an invalid lane will   |
> |                        | return zero.                               |
> +------------------------+--------------------------------------------+
> | bound\_ctrl:0 (GFX11+) | Disables data sharing with invalid lanes.  |
> +------------------------+--------------------------------------------+

::: {.warning}
::: {.title}
Warning
:::

For historical reasons, *bound\_ctrl:0* has the same meaning as
*bound\_ctrl:1* for older architectures.
:::

#### fi <a id="amdgpu_synid_fi16"></a>

Controls interaction with *inactive* lanes for *dpp16* instructions. The
default value is zero.

Note: *inactive* lanes are those whose
`exec<amdgpu_synid_exec>`{.interpreted-text role="ref"} mask bit is
zero.

>   Syntax   Description
>   -------- -----------------------------------------------------------------------------------------------------------------------
>   fi:0     Interaction with inactive lanes is controlled by `bound_ctrl<amdgpu_synid_bound_ctrl>`{.interpreted-text role="ref"}.
>   fi:1     Fetch pre-existing values from inactive lanes.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

### SDWA Modifiers

#### clamp

See a description `here<amdgpu_synid_clamp>`{.interpreted-text
role="ref"}.

#### omod

See a description `here<amdgpu_synid_omod>`{.interpreted-text
role="ref"}.

#### dst\_sel <a id="amdgpu_synid_dst_sel"></a>

Selects which bits in the destination are affected. By default, all bits
are affected.

>   Syntax             Description
>   ------------------ -----------------
>   dst\_sel:DWORD     Use bits 31:0.
>   dst\_sel:BYTE\_0   Use bits 7:0.
>   dst\_sel:BYTE\_1   Use bits 15:8.
>   dst\_sel:BYTE\_2   Use bits 23:16.
>   dst\_sel:BYTE\_3   Use bits 31:24.
>   dst\_sel:WORD\_0   Use bits 15:0.
>   dst\_sel:WORD\_1   Use bits 31:16.

#### dst\_unused <a id="amdgpu_synid_dst_unused"></a>

Controls what to do with the bits in the destination which are not
selected by `dst_sel<amdgpu_synid_dst_sel>`{.interpreted-text
role="ref"}. By default, unused bits are preserved.

>   Syntax                         Description
>   ------------------------------ ------------------------------------------
>   dst\_unused:UNUSED\_PAD        Pad with zeros.
>   dst\_unused:UNUSED\_SEXT       Sign-extend upper bits, zero lower bits.
>   dst\_unused:UNUSED\_PRESERVE   Preserve bits.

#### src0\_sel <a id="amdgpu_synid_src0_sel"></a>

Controls which bits in the src0 are used. By default, all bits are used.

>   Syntax              Description
>   ------------------- -----------------
>   src0\_sel:DWORD     Use bits 31:0.
>   src0\_sel:BYTE\_0   Use bits 7:0.
>   src0\_sel:BYTE\_1   Use bits 15:8.
>   src0\_sel:BYTE\_2   Use bits 23:16.
>   src0\_sel:BYTE\_3   Use bits 31:24.
>   src0\_sel:WORD\_0   Use bits 15:0.
>   src0\_sel:WORD\_1   Use bits 31:16.

#### src1\_sel <a id="amdgpu_synid_src1_sel"></a>

Controls which bits in the src1 are used. By default, all bits are used.

>   Syntax              Description
>   ------------------- -----------------
>   src1\_sel:DWORD     Use bits 31:0.
>   src1\_sel:BYTE\_0   Use bits 7:0.
>   src1\_sel:BYTE\_1   Use bits 15:8.
>   src1\_sel:BYTE\_2   Use bits 23:16.
>   src1\_sel:BYTE\_3   Use bits 31:24.
>   src1\_sel:WORD\_0   Use bits 15:0.
>   src1\_sel:WORD\_1   Use bits 31:16.

### SDWA Operand Modifiers <a id="amdgpu_synid_sdwa_operand_modifiers"></a>

Operand modifiers are not used separately. They are applied to source
operands.

#### abs

See a description `here<amdgpu_synid_abs>`{.interpreted-text
role="ref"}.

#### neg

See a description `here<amdgpu_synid_neg>`{.interpreted-text
role="ref"}.

#### sext <a id="amdgpu_synid_sext"></a>

Sign-extends the value of a (sub-dword) integer operand to fill all 32
bits.

Valid for integer operands only.

>   Syntax              Description
>   ------------------- ----------------------------
>   sext(\<operand\>)   Sign-extend operand value.

Examples:

::: {.parsed-literal}
sext(v4) sext(v255)
:::

### VOP3 Modifiers

#### bitop3 <a id="amdgpu_synid_bitop3"></a>

Used in certain instructions to encode the truth table for the
instruction.

#### op\_sel <a id="amdgpu_synid_vop3_op_sel"></a>

Selects the low \[15:0\] or high \[31:16\] operand bits for source and
destination operands. By default, low bits are used for all operands.

The number of values specified with the op\_sel modifier must match the
number of instruction operands (both source and destination). The first
value controls src0, the second value controls src1 and so on, except
that the last value controls destination. The value 0 selects the low
bits, while 1 selects the high bits.

Note: op\_sel modifier affects 16-bit operands only. For 32-bit
operands, the value specified by op\_sel must be 0.

>   Syntax                                    Description
>   ----------------------------------------- --------------------------------------------------------------
>   op\_sel:\[{0..1},{0..1}\]                 Select operand bits for instructions with 1 source operand.
>   op\_sel:\[{0..1},{0..1},{0..1}\]          Select operand bits for instructions with 2 source operands.
>   op\_sel:\[{0..1},{0..1},{0..1},{0..1}\]   Select operand bits for instructions with 3 source operands.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
op\_sel:\[0,0\] op\_sel:\[0,1\]
:::

#### dpp\_op\_sel <a id="amdgpu_synid_dpp_op_sel"></a>

This is a special version of *op\_sel* used for *permlane* opcodes to
specify dpp-like mode bits - `fi<amdgpu_synid_fi16>`{.interpreted-text
role="ref"} and `bound_ctrl<amdgpu_synid_bound_ctrl>`{.interpreted-text
role="ref"}.

>   Syntax                      Description
>   --------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   op\_sel:\[{0..1},{0..1}\]   The first bit specifies `fi<amdgpu_synid_fi16>`{.interpreted-text role="ref"}, the second bit specifies `bound_ctrl<amdgpu_synid_bound_ctrl>`{.interpreted-text role="ref"}.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
op\_sel:\[0,0\]
:::

#### clamp <a id="amdgpu_synid_clamp"></a>

Clamp meaning depends on instruction.

For *v\_cmp* instructions, clamp modifier indicates that the compare
signals if a floating-point exception occurs. By default, signaling is
disabled.

For integer operations, clamp modifier indicates that the result must be
clamped to the largest and smallest representable value. By default,
there is no clamping.

For floating-point operations, clamp modifier indicates that the result
must be clamped to the range \[0.0, 1.0\]. By default, there is no
clamping.

Note: clamp modifier is applied after
`output modifiers<amdgpu_synid_omod>`{.interpreted-text role="ref"} (if
any).

>   Syntax   Description
>   -------- ----------------------------------
>   clamp    Enables clamping (or signaling).

#### omod <a id="amdgpu_synid_omod"></a>

Specifies if an output modifier must be applied to the result. It is
assumed that the result is a floating-point number.

By default, no output modifiers are applied.

Note: output modifiers are applied before
`clamping<amdgpu_synid_clamp>`{.interpreted-text role="ref"} (if any).

>   Syntax   Description
>   -------- -----------------------------
>   mul:2    Multiply the result by 2.
>   mul:4    Multiply the result by 4.
>   div:2    Multiply the result by 0.5.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
mul:2 mul:x // x must be equal to 2 or 4
:::

### VOP3 Operand Modifiers <a id="amdgpu_synid_vop3_operand_modifiers"></a>

Operand modifiers are not used separately. They are applied to source
operands.

#### abs <a id="amdgpu_synid_abs"></a>

Computes the absolute value of its operand. Must be applied before
`neg<amdgpu_synid_neg>`{.interpreted-text role="ref"} (if any). Valid
for floating-point operands only.

>   Syntax             Description
>   ------------------ -----------------------------------------------------
>   abs(\<operand\>)   Get the absolute value of a floating-point operand.
>   \|\<operand\>\|    The same as above (an SP3 syntax).

Note: avoid using SP3 syntax with operands specified as expressions
because the trailing \'\|\' may be misinterpreted. Such operands should
be enclosed into additional parentheses, as shown in examples below.

Examples:

::: {.parsed-literal}
abs(v36) \|v36\| abs(xy)\| // additional parentheses are required
:::

#### neg <a id="amdgpu_synid_neg"></a>

Computes the negative value of its operand. Must be applied after
`abs<amdgpu_synid_abs>`{.interpreted-text role="ref"} (if any). Valid
for floating-point operands only.

>   Syntax             Description
>   ------------------ -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
>   neg(\<operand\>)   Get the negative value of a floating-point operand. An optional `abs<amdgpu_synid_abs>`{.interpreted-text role="ref"} modifier may be applied to the operand before negation.
>   -\<operand\>       The same as above (an SP3 syntax).

Note: SP3 syntax is supported with limitations because of a potential
ambiguity. Currently, it is allowed in the following cases:

-   Before a register.
-   Before an `abs<amdgpu_synid_abs>`{.interpreted-text role="ref"}
    modifier.
-   Before an SP3 `abs<amdgpu_synid_abs>`{.interpreted-text role="ref"}
    modifier.

In all other cases, \"-\" is handled as a part of an expression that
follows the sign.

Examples:

::: {.parsed-literal}
// Operands with negate modifiers neg(v\[0\]) neg(1.0) neg(abs(v0)) -v5
-abs(v5) -\|v5\|

// Expressions where \"-\" has a different meaning -1 -x+y
:::

### VOP3P Modifiers

This section describes modifiers of *regular* VOP3P instructions.

*v\_mad\_mix\** and *v\_fma\_mix\** instructions use these modifiers
`in a special manner<amdgpu_synid_mad_mix>`{.interpreted-text
role="ref"}.

#### op\_sel <a id="amdgpu_synid_op_sel"></a>

Selects the low \[15:0\] or high \[31:16\] operand bits as input to the
operation, which results in the lower-half of the destination. By
default, low 16 bits are used for all operands.

The number of values specified by the *op\_sel* modifier must match the
number of source operands. The first value controls src0, the second
value controls src1 and so on.

The value 0 selects the low bits, while 1 selects the high bits.

>   Syntax                             Description
>   ---------------------------------- --------------------------------------------------------------
>   op\_sel:\[{0..1}\]                 Select operand bits for instructions with 1 source operand.
>   op\_sel:\[{0..1},{0..1}\]          Select operand bits for instructions with 2 source operands.
>   op\_sel:\[{0..1},{0..1},{0..1}\]   Select operand bits for instructions with 3 source operands.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
op\_sel:\[0,0\] op\_sel:\[0,1,0\]
:::

#### op\_sel\_hi <a id="amdgpu_synid_op_sel_hi"></a>

Selects the low \[15:0\] or high \[31:16\] operand bits as input to the
operation, which results in the upper-half of the destination. By
default, high 16 bits are used for all operands.

The number of values specified by the *op\_sel\_hi* modifier must match
the number of source operands. The first value controls src0, the second
value controls src1 and so on.

The value 0 selects the low bits, while 1 selects the high bits.

>   Syntax                                 Description
>   -------------------------------------- --------------------------------------------------------------
>   op\_sel\_hi:\[{0..1}\]                 Select operand bits for instructions with 1 source operand.
>   op\_sel\_hi:\[{0..1},{0..1}\]          Select operand bits for instructions with 2 source operands.
>   op\_sel\_hi:\[{0..1},{0..1},{0..1}\]   Select operand bits for instructions with 3 source operands.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
op\_sel\_hi:\[0,0\] op\_sel\_hi:\[0,0,1\]
:::

#### neg\_lo <a id="amdgpu_synid_neg_lo"></a>

Specifies whether to change the sign of operand values selected by
`op_sel<amdgpu_synid_op_sel>`{.interpreted-text role="ref"}. These
values are then used as input to the operation, which results in the
upper-half of the destination.

The number of values specified by this modifier must match the number of
source operands. The first value controls src0, the second value
controls src1 and so on.

The value 0 indicates that the corresponding operand value is used
unmodified, the value 1 indicates that the negative value of the operand
must be used.

By default, operand values are used unmodified.

This modifier is valid for floating-point operands only.

>   Syntax                             Description
>   ---------------------------------- -------------------------------------------------------------------
>   neg\_lo:\[{0..1}\]                 Select affected operands for instructions with 1 source operand.
>   neg\_lo:\[{0..1},{0..1}\]          Select affected operands for instructions with 2 source operands.
>   neg\_lo:\[{0..1},{0..1},{0..1}\]   Select affected operands for instructions with 3 source operands.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
neg\_lo:\[0\] neg\_lo:\[0,1\]
:::

#### neg\_hi <a id="amdgpu_synid_neg_hi"></a>

Specifies whether to change sign of operand values selected by
`op_sel_hi<amdgpu_synid_op_sel_hi>`{.interpreted-text role="ref"}. These
values are then used as input to the operation, which results in the
upper-half of the destination.

The number of values specified by this modifier must match the number of
source operands. The first value controls src0, the second value
controls src1 and so on.

The value 0 indicates that the corresponding operand value is used
unmodified, the value 1 indicates that the negative value of the operand
must be used.

By default, operand values are used unmodified.

This modifier is valid for floating-point operands only.

>   Syntax                             Description
>   ---------------------------------- -------------------------------------------------------------------
>   neg\_hi:\[{0..1}\]                 Select affected operands for instructions with 1 source operand.
>   neg\_hi:\[{0..1},{0..1}\]          Select affected operands for instructions with 2 source operands.
>   neg\_hi:\[{0..1},{0..1},{0..1}\]   Select affected operands for instructions with 3 source operands.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
neg\_hi:\[1,0\] neg\_hi:\[0,1,1\]
:::

#### clamp

See a description `here<amdgpu_synid_clamp>`{.interpreted-text
role="ref"}.

### VOP3P MAD\_MIX/FMA\_MIX Modifiers <a id="amdgpu_synid_mad_mix"></a>

*v\_mad\_mix\** and *v\_fma\_mix\** instructions use *op\_sel* and
*op\_sel\_hi* modifiers in a manner different from *regular* VOP3P
instructions.

See a description below.

#### m\_op\_sel <a id="amdgpu_synid_mad_mix_op_sel"></a>

This operand has meaning only for 16-bit source operands, as indicated
by `m_op_sel_hi<amdgpu_synid_mad_mix_op_sel_hi>`{.interpreted-text
role="ref"}. It specifies to select either the low \[15:0\] or high
\[31:16\] operand bits as input to the operation.

The number of values specified by the *op\_sel* modifier must match the
number of source operands. The first value controls src0, the second
value controls src1 and so on.

The value 0 indicates the low bits, the value 1 indicates the high 16
bits.

By default, low bits are used for all operands.

>   Syntax                             Description
>   ---------------------------------- ----------------------------------------------------
>   op\_sel:\[{0..1},{0..1},{0..1}\]   Select the location of each 16-bit source operand.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
op\_sel:\[0,1\]
:::

#### m\_op\_sel\_hi <a id="amdgpu_synid_mad_mix_op_sel_hi"></a>

Selects the size of source operands: either 32 bits or 16 bits. By
default, 32 bits are used for all source operands.

The number of values specified by the *op\_sel\_hi* modifier must match
the number of source operands. The first value controls src0, the second
value controls src1 and so on.

The value 0 indicates 32 bits, the value 1 indicates 16 bits.

The location of 16 bits in the operand may be specified by
`m_op_sel<amdgpu_synid_mad_mix_op_sel>`{.interpreted-text role="ref"}.

>   Syntax                                 Description
>   -------------------------------------- -----------------------------------------
>   op\_sel\_hi:\[{0..1},{0..1},{0..1}\]   Select the size of each source operand.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
op\_sel\_hi:\[1,1,1\]
:::

#### abs

See a description `here<amdgpu_synid_abs>`{.interpreted-text
role="ref"}.

#### neg

See a description `here<amdgpu_synid_neg>`{.interpreted-text
role="ref"}.

#### clamp

See a description `here<amdgpu_synid_clamp>`{.interpreted-text
role="ref"}.

### VOP3P MFMA Modifiers

#### cbsz <a id="amdgpu_synid_cbsz"></a>

Specifies a broadcast mode.

>   Syntax            Description
>   ----------------- -------------------
>   cbsz:\[{0..7}\]   A broadcast mode.

Note: numeric value may be specified as either an
`integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

#### abid <a id="amdgpu_synid_abid"></a>

Specifies matrix A group select.

>   Syntax             Description
>   ------------------ ---------------------------
>   abid:\[{0..15}\]   Matrix A group select id.

Note: numeric value may be specified as either an
`integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

#### blgp <a id="amdgpu_synid_blgp"></a>

Specifies matrix B lane group pattern.

>   Syntax            Description
>   ----------------- ------------------------------
>   blgp:\[{0..7}\]   Matrix B lane group pattern.

Note: numeric value may be specified as either an
`integer number<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or an
`absolute expression<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

#### neg <a id="amdgpu_synid_mfma_neg"></a>

Indicates operands that must be negated before the operation. The number
of values specified by this modifier must match the number of source
operands. The first value controls src0, the second value controls src1
and so on.

The value 0 indicates that the corresponding operand value is used
unmodified, the value 1 indicates that the operand value must be negated
before the operation.

By default, operand values are used unmodified.

>   Syntax                         Description
>   ------------------------------ -------------------------------------------------------------
>   neg:\[{0..1},{0..1},{0..1}\]   Select operands which must be negated before the operation.

Note: numeric values may be specified as either
`integer numbers<amdgpu_synid_integer_number>`{.interpreted-text
role="ref"} or
`absolute expressions<amdgpu_synid_absolute_expression>`{.interpreted-text
role="ref"}.

Examples:

::: {.parsed-literal}
neg:\[0,1,1\]
:::
