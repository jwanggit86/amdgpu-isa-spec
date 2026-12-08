[//]: # (Automatically generated file, do not edit!)

<a id="amdgpu_synid_gfx950_addr"></a>

## addr

Instruction input.

*Size:* 2 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v)

<a id="amdgpu_synid_gfx950_data0"></a>

## data0

Instruction input.

*Size:* 4 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_vdst_20faeb"></a>

## vdst

size = str(operand.size_in_bits)
if 'atomic' in inst.name:

    Data returned by a {size}-bit atomic flat instruction.

    This is an optional operand. It must be used if and only if glc@modifier is specified.

if inst.name.startswith('v_wmma_'):

    4 dwords if wavefront size is 64, otherwise 8 dwords.

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_data1"></a>

## data1

Instruction input.

*Size:* 2 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_data"></a>

## data

Instruction input.

*Size:* 4 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_saddr"></a>

## saddr

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_vdata"></a>

## vdata

# FIXME: correct vdata description for non-d16 opcodes
if '_d16_' in inst.name and isa.arch <= 8:

    16-bit data to store by a buffer instruction.

if   inst.name.endswith('_d16_xy'):   dim = 2
elif inst.name.endswith('_d16_xyz'):  dim = 3
elif inst.name.endswith('_d16_xyzw'): dim = 4
else:                                 dim = 1
unpacked = f'{dim} dwords'
packed = {2: '1 dword', 3: '2 dwords', 4: '2 dwords'}.get(dim)
if isa.arch == 8 and dim > 1:

    depends on GFX8 GPU revision:

    * {unpacked} for GFX8.0. This H/W supports no packing.
    * {packed} for GFX8.1+. This H/W supports data packing.

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_vaddr"></a>

## vaddr

if isa.arch == 7:

    This is an optional operand which may specify a 64-bit address, offset and/or index.

else:

    This is an optional operand which may specify offset and/or index.

if isa.arch == 7:

    0, 1 or 2 dwords. Size is controlled by modifiers addr64@modifier, offen@modifier and idxen@modifier:

    * If only addr64@modifier is specified, this operand supplies a 64-bit address. Size is 2 dwords.
    * If only idxen@modifier is specified, this operand supplies an index. Size is 1 dword.
    * If only offen@modifier is specified, this operand supplies an offset. Size is 1 dword.
    * If both idxen@modifier and offen@modifier are specified, index is in the first register and offset is in the second. Size is 2 dwords.
    * If none of these modifiers are specified, this operand must be set to off@operand.
    * All other combinations of these modifiers are illegal.

else:

    0, 1 or 2 dwords. Size is controlled by modifiers offen@modifier and idxen@modifier:

    * If only idxen@modifier is specified, this operand supplies an index. Size is 1 dword.
    * If only offen@modifier is specified, this operand supplies an offset. Size is 1 dword.
    * If both modifiers are specified, index is in the first register and offset is in the second. Size is 2 dwords.
    * If none of these modifiers are specified, this operand must be set to off@operand.

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v)

<a id="amdgpu_synid_gfx950_srsrc"></a>

## srsrc

Buffer resource constant which defines the address and characteristics of the buffer in memory.

*Size:* 4 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_soffset_756db5"></a>

## soffset

An unsigned byte offset.

*Size:* 1 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_sdata_a1a687"></a>

## sdata

if 'atomic' in inst.name:

    Input data for an atomic instruction.

    Optionally may serve as an output data:

    * If glc@modifier is specified, gets the memory value before the operation.

*Size:* 1 dword(s).

*Operands:* [simm8](../AMDGPUOperandSyntax.md#amdgpu_synid_simm8)

<a id="amdgpu_synid_gfx950_sbase"></a>

## sbase

if 'scratch' in inst.name:

    This operand is ignored by H/W and flat_scratch@operand is supplied instead.

elif 'buffer' in inst.name:

    A 128-bit buffer resource constant for scalar memory operations which provides a base address, a size and a stride.

else:

    A 64-bit base address for scalar memory operations.

*Size:* 4 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_soffset_f19500"></a>

## soffset

if isa.arch == 8:

    An unsigned byte offset added to the base address to get memory address.

elif 'buffer' in inst.name:

    An unsigned 20-bit offset added to the base address to get memory address.

else:

    An offset added to the base address to get memory address.

    * If offset is specified as a register, it supplies an unsigned byte offset.
    * If offset is specified as a 21-bit immediate, it supplies a signed byte offset.

*Size:* 1 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_sdata_afbdfd"></a>

## sdata

if 'atomic' in inst.name:

    Input data for an atomic instruction.

    Optionally may serve as an output data:

    * If glc@modifier is specified, gets the memory value before the operation.

*Size:* 16 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_sdata_695eef"></a>

## sdata

if 'atomic' in inst.name:

    Input data for an atomic instruction.

    Optionally may serve as an output data:

    * If glc@modifier is specified, gets the memory value before the operation.

*Size:* 4 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_sdst_58c0d4"></a>

## sdst

Instruction output.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_ssrc0_4d9569"></a>

## ssrc0

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [literal](../AMDGPUOperandSyntax.md#amdgpu_synid_literal), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_sdst_74a51f"></a>

## sdst

Instruction output.

if operand.type == 'm64':

    1 dword if wavefront size is 32, otherwise 2 dwords.

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_ssrc0_57210f"></a>

## ssrc0

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_ssrc1_4d9569"></a>

## ssrc1

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [literal](../AMDGPUOperandSyntax.md#amdgpu_synid_literal), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_ssrc0_2dad19"></a>

## ssrc0

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_ssrc1_2dad19"></a>

## ssrc1

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_ssrc1_d75237"></a>

## ssrc1

Instruction input.

*Size:* 1 dword(s).

*Operands:* [simm4](../AMDGPUOperandSyntax.md#amdgpu_synid_simm4)

<a id="amdgpu_synid_gfx950_simm16_4fcd37"></a>

## simm16

Instruction input.

*Size:* 1 dword(s).

*Operands:* [simm16](../AMDGPUOperandSyntax.md#amdgpu_synid_simm16)

<a id="amdgpu_synid_gfx950_simm16_978ff2"></a>

## simm16

Instruction input.

*Size:* 1 dword(s).

*Operands:* [label](../AMDGPUOperandSyntax.md#amdgpu_synid_label)

<a id="amdgpu_synid_gfx950_sdst_cbb96d"></a>

## sdst

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_simm16_2ce9a4"></a>

## simm16

Instruction input.

*Size:* 1 dword(s).

*Operands:* [hwreg](../AMDGPUOperandSyntax.md#amdgpu_synid_hwreg)

<a id="amdgpu_synid_gfx950_simm16_a2a19d"></a>

## simm16

Instruction output.

*Size:* 1 dword(s).

*Operands:* [hwreg](../AMDGPUOperandSyntax.md#amdgpu_synid_hwreg)

<a id="amdgpu_synid_gfx950_literal_4c2690"></a>

## literal

Instruction input.

*Size:* 1 dword(s).

*Operands:* [simm32](../AMDGPUOperandSyntax.md#amdgpu_synid_simm32)

<a id="amdgpu_synid_gfx950_simm16_03cae7"></a>

## simm16

Instruction input.

*Size:* 1 dword(s).

*Operands:* [sendmsg](../AMDGPUOperandSyntax.md#amdgpu_synid_sendmsg)

<a id="amdgpu_synid_gfx950_simm16_ddd34c"></a>

## simm16

Instruction input.

*Size:* 1 dword(s).

*Operands:* [waitcnt](../AMDGPUOperandSyntax.md#amdgpu_synid_waitcnt)

<a id="amdgpu_synid_gfx950_vdst_e33b41"></a>

## vdst

Instruction output.

if inst.name.startswith('v_wmma_'):

    4 dwords if wavefront size is 64, otherwise 8 dwords.

*Operands:* [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_src0_f3807e"></a>

## src0

Instruction input.

*Size:* 1 dword(s).

*Operands:* [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_vsrc0_f3807e"></a>

## vsrc0

Instruction input.

*Size:* 1 dword(s).

*Operands:* [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_vdst_1ecc19"></a>

## vdst

Instruction output.

if inst.name.startswith('v_wmma_'):

    4 dwords if wavefront size is 64, otherwise 8 dwords.

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v)

<a id="amdgpu_synid_gfx950_src0_7848ff"></a>

## src0

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [lds_direct](../AMDGPUOperandSyntax.md#amdgpu_synid_lds_direct), [literal](../AMDGPUOperandSyntax.md#amdgpu_synid_literal), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_vsrc0_91043b"></a>

## vsrc0

Instruction input.

*Size:* 2 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v)

<a id="amdgpu_synid_gfx950_vsrc0_7dc68f"></a>

## vsrc0

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_src0_3840c6"></a>

## src0

Instruction output.

*Size:* 1 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v)

<a id="amdgpu_synid_gfx950_vdst_e9160d"></a>

## vdst

Instruction output.

*Size:* 1 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch)

<a id="amdgpu_synid_gfx950_src0_1d4114"></a>

## src0

attr0.x through attr63.w, parameter attribute and channel to be interpolated

<a id="amdgpu_synid_gfx950_vcc"></a>

## vcc

if isa.arch >= 10:

    Vector condition code. This operand depends on wavefront size:

    * Should be vcc_lo@operand if wavefront size is 32.
    * Should be vcc@operand if wavefront size is 64.

<a id="amdgpu_synid_gfx950_vsrc1_91043b"></a>

## vsrc1

Instruction input.

*Size:* 2 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v)

<a id="amdgpu_synid_gfx950_vsrc1_23d7c8"></a>

## vsrc1

Instruction input.

*Size:* 1 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_src0_7b6d9d"></a>

## src0

Instruction input.

*Size:* 1 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [literal](../AMDGPUOperandSyntax.md#amdgpu_synid_literal), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_vsrc0_7b6d9d"></a>

## vsrc0

Instruction input.

*Size:* 1 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [literal](../AMDGPUOperandSyntax.md#amdgpu_synid_literal), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_literal_4fcd37"></a>

## literal

Instruction input.

*Size:* 1 dword(s).

*Operands:* [simm16](../AMDGPUOperandSyntax.md#amdgpu_synid_simm16)

<a id="amdgpu_synid_gfx950_src1_7dc68f"></a>

## src1

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_src2_7dc68f"></a>

## src2

Instruction input.

*Size:* 2 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_src1_9da79e"></a>

## src1

Instruction input.

*Size:* 16 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v)

<a id="amdgpu_synid_gfx950_sdst_39021b"></a>

## sdst

Instruction output.

if operand.type == 'm64':

    1 dword if wavefront size is 32, otherwise 2 dwords.

*Operands:* [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_src2_70c4bd"></a>

## src2

Instruction input.

*Size:* 4 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v)

<a id="amdgpu_synid_gfx950_src1_f93a17"></a>

## src1

Instruction input.

*Size:* 1 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc)

<a id="amdgpu_synid_gfx950_src0_3f9320"></a>

## src0

Instruction input.

*Size:* 8 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_src1_3f9320"></a>

## src1

Instruction input.

*Size:* 8 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a)

<a id="amdgpu_synid_gfx950_src2_13a2b1"></a>

## src2

Instruction input.

*Size:* 32 dword(s).

*Operands:* [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [a](../AMDGPUOperandSyntax.md#amdgpu_synid_a), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst)

<a id="amdgpu_synid_gfx950_scale_src0"></a>

## scale_src0

Instruction input.

*Size:* 1 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)

<a id="amdgpu_synid_gfx950_scale_src1"></a>

## scale_src1

Instruction input.

*Size:* 1 dword(s).

*Operands:* [s](../AMDGPUOperandSyntax.md#amdgpu_synid_s), [m0](../AMDGPUOperandSyntax.md#amdgpu_synid_m0), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [fconst](../AMDGPUOperandSyntax.md#amdgpu_synid_fconst), [vccz](../AMDGPUOperandSyntax.md#amdgpu_synid_vccz), [execz](../AMDGPUOperandSyntax.md#amdgpu_synid_execz), [scc](../AMDGPUOperandSyntax.md#amdgpu_synid_scc), [shared_base](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_base), [shared_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_shared_limit), [private_base](../AMDGPUOperandSyntax.md#amdgpu_synid_private_base), [private_limit](../AMDGPUOperandSyntax.md#amdgpu_synid_private_limit), [pops_exiting_wave_id](../AMDGPUOperandSyntax.md#amdgpu_synid_pops_exiting_wave_id), [v](../AMDGPUOperandSyntax.md#amdgpu_synid_v), [iconst](../AMDGPUOperandSyntax.md#amdgpu_synid_iconst), [ttmp](../AMDGPUOperandSyntax.md#amdgpu_synid_ttmp), [xnack_mask](../AMDGPUOperandSyntax.md#amdgpu_synid_xnack_mask), [flat_scratch](../AMDGPUOperandSyntax.md#amdgpu_synid_flat_scratch), [vcc](../AMDGPUOperandSyntax.md#amdgpu_synid_vcc), [exec](../AMDGPUOperandSyntax.md#amdgpu_synid_exec)
