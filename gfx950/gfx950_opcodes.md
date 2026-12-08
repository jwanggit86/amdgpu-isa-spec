[//]: # (Automatically generated file, do not edit!)

# Opcodes

## DS

<a id="amdgpu_synid_gfx950_op_ds_add_f32"></a>

**ds_add_f32**<br>
Add two single-precision float values stored in the data register and a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_add_f64"></a>

**ds_add_f64**<br>
Add a double-precision float value in the data register to a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_add_rtn_f32"></a>

**ds_add_rtn_f32**<br>
Add two single-precision float values stored in the data register and a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_add_rtn_f64"></a>

**ds_add_rtn_f64**<br>
Add a double-precision float value in the data register to a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_add_rtn_u32"></a>

**ds_add_rtn_u32**<br>
Add two unsigned 32-bit integer values stored in the data register and a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_add_rtn_u64"></a>

**ds_add_rtn_u64**<br>
Add two unsigned 64-bit integer values stored in the data register and a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_add_u32"></a>

**ds_add_u32**<br>
Add two unsigned 32-bit integer values stored in the data register and a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_add_u64"></a>

**ds_add_u64**<br>
Add two unsigned 64-bit integer values stored in the data register and a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_and_b32"></a>

**ds_and_b32**<br>
Calculate bitwise AND given two unsigned 32-bit integer values stored in the data register and a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_and_b64"></a>

**ds_and_b64**<br>
Calculate bitwise AND given two unsigned 64-bit integer values stored in the data register and a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_and_rtn_b32"></a>

**ds_and_rtn_b32**<br>
Calculate bitwise AND given two unsigned 32-bit integer values stored in the data register and a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_and_rtn_b64"></a>

**ds_and_rtn_b64**<br>
Calculate bitwise AND given two unsigned 64-bit integer values stored in the data register and a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_append"></a>

**ds_append**<br>
Add (count_bits(exec_mask)) to the value stored in DS memory at (M0.base + instr_offset) if GDS, or at instr_offset if LDS.  Return the pre-operation value to VGPRs.

<a id="amdgpu_synid_gfx950_op_ds_bpermute_b32"></a>

**ds_bpermute_b32**<br>
Backward permute.  This does not access LDS memory and may be called even if no LDS memory is allocated to the wave.  It uses LDS hardware to implement an arbitrary swizzle across threads in a wavefront.  Note the address passed in is the thread ID multiplied by 4.  Note that EXEC mask is applied to both VGPR read and write.  If src_lane selects a disabled thread then zero is returned.  See also DS_PERMUTE_B32.

<a id="amdgpu_synid_gfx950_op_ds_cmpst_b32"></a>

**ds_cmpst_b32**<br>
Compare an unsigned 32-bit integer value in the data comparison register with a location in a data share, and modify the memory location with a value in the data source register if the comparison is equal.

<a id="amdgpu_synid_gfx950_op_ds_cmpst_b64"></a>

**ds_cmpst_b64**<br>
Compare an unsigned 64-bit integer value in the data comparison register with a location in a data share, and modify the memory location with a value in the data source register if the comparison is equal.

<a id="amdgpu_synid_gfx950_op_ds_cmpst_f32"></a>

**ds_cmpst_f32**<br>
Compare a single-precision float value in the data comparison register with a location in a data share, and modify the memory location with a value in the data source register if the comparison is equal.

<a id="amdgpu_synid_gfx950_op_ds_cmpst_f64"></a>

**ds_cmpst_f64**<br>
Compare a double-precision float value in the data comparison register with a location in a data share, and modify the memory location with a value in the data source register if the comparison is equal.

<a id="amdgpu_synid_gfx950_op_ds_cmpst_rtn_b32"></a>

**ds_cmpst_rtn_b32**<br>
Compare an unsigned 32-bit integer value in the data comparison register with a location in a data share, and modify the memory location with a value in the data source register if the comparison is equal.

<a id="amdgpu_synid_gfx950_op_ds_cmpst_rtn_b64"></a>

**ds_cmpst_rtn_b64**<br>
Compare an unsigned 64-bit integer value in the data comparison register with a location in a data share, and modify the memory location with a value in the data source register if the comparison is equal.

<a id="amdgpu_synid_gfx950_op_ds_cmpst_rtn_f32"></a>

**ds_cmpst_rtn_f32**<br>
Compare a single-precision float value in the data comparison register with a location in a data share, and modify the memory location with a value in the data source register if the comparison is equal.

<a id="amdgpu_synid_gfx950_op_ds_cmpst_rtn_f64"></a>

**ds_cmpst_rtn_f64**<br>
Compare a double-precision float value in the data comparison register with a location in a data share, and modify the memory location with a value in the data source register if the comparison is equal.

<a id="amdgpu_synid_gfx950_op_ds_condxchg32_rtn_b64"></a>

**ds_condxchg32_rtn_b64**<br>
Perform 2 conditional write exchanges, where each conditional write exchange writes a 32 bit value from a data register to a location in data share iff the most significant bit of the data value is set.

<a id="amdgpu_synid_gfx950_op_ds_consume"></a>

**ds_consume**<br>
Subtract (count_bits(exec_mask)) from the value stored in DS memory at (M0.base + instr_offset) if GDS, or at instr_offset if LDS.  Return the pre-operation value to VGPRs.

<a id="amdgpu_synid_gfx950_op_ds_dec_rtn_u32"></a>

**ds_dec_rtn_u32**<br>
Decrement an unsigned 32-bit integer value from a location in a data share with wraparound to a value in the data register if the decrement yields a negative value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_dec_rtn_u64"></a>

**ds_dec_rtn_u64**<br>
Decrement an unsigned 64-bit integer value from a location in a data share with wraparound to a value in the data register if the decrement yields a negative value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_dec_u32"></a>

**ds_dec_u32**<br>
Decrement an unsigned 32-bit integer value from a location in a data share with wraparound to a value in the data register if the decrement yields a negative value.

<a id="amdgpu_synid_gfx950_op_ds_dec_u64"></a>

**ds_dec_u64**<br>
Decrement an unsigned 64-bit integer value from a location in a data share with wraparound to a value in the data register if the decrement yields a negative value.

<a id="amdgpu_synid_gfx950_op_ds_inc_rtn_u32"></a>

**ds_inc_rtn_u32**<br>
Increment an unsigned 32-bit integer value from a location in a data share with wraparound to 0 if the value exceeds a value in the data register. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_inc_rtn_u64"></a>

**ds_inc_rtn_u64**<br>
Increment an unsigned 64-bit integer value from a location in a data share with wraparound to 0 if the value exceeds a value in the data register. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_inc_u32"></a>

**ds_inc_u32**<br>
Increment an unsigned 32-bit integer value from a location in a data share with wraparound to 0 if the value exceeds a value in the data register.

<a id="amdgpu_synid_gfx950_op_ds_inc_u64"></a>

**ds_inc_u64**<br>
Increment an unsigned 64-bit integer value from a location in a data share with wraparound to 0 if the value exceeds a value in the data register.

<a id="amdgpu_synid_gfx950_op_ds_max_f32"></a>

**ds_max_f32**<br>
Select the maximum of two single-precision float inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_max_f64"></a>

**ds_max_f64**<br>
Select the maximum of two double-precision float inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_max_i32"></a>

**ds_max_i32**<br>
Select the maximum of two signed 32-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_max_i64"></a>

**ds_max_i64**<br>
Select the maximum of two signed 64-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_max_rtn_f32"></a>

**ds_max_rtn_f32**<br>
Select the maximum of two single-precision float inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_max_rtn_f64"></a>

**ds_max_rtn_f64**<br>
Select the maximum of two double-precision float inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_max_rtn_i32"></a>

**ds_max_rtn_i32**<br>
Select the maximum of two signed 32-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_max_rtn_i64"></a>

**ds_max_rtn_i64**<br>
Select the maximum of two signed 64-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_max_rtn_u32"></a>

**ds_max_rtn_u32**<br>
Select the maximum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_max_rtn_u64"></a>

**ds_max_rtn_u64**<br>
Select the maximum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_max_u32"></a>

**ds_max_u32**<br>
Select the maximum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_max_u64"></a>

**ds_max_u64**<br>
Select the maximum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_min_f32"></a>

**ds_min_f32**<br>
Select the minimum of two single-precision float inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_min_f64"></a>

**ds_min_f64**<br>
Select the minimum of two double-precision float inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_min_i32"></a>

**ds_min_i32**<br>
Select the minimum of two signed 32-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_min_i64"></a>

**ds_min_i64**<br>
Select the minimum of two signed 64-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_min_rtn_f32"></a>

**ds_min_rtn_f32**<br>
Select the minimum of two single-precision float inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_min_rtn_f64"></a>

**ds_min_rtn_f64**<br>
Select the minimum of two double-precision float inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_min_rtn_i32"></a>

**ds_min_rtn_i32**<br>
Select the minimum of two signed 32-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_min_rtn_i64"></a>

**ds_min_rtn_i64**<br>
Select the minimum of two signed 64-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_min_rtn_u32"></a>

**ds_min_rtn_u32**<br>
Select the minimum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_min_rtn_u64"></a>

**ds_min_rtn_u64**<br>
Select the minimum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_min_u32"></a>

**ds_min_u32**<br>
Select the minimum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_min_u64"></a>

**ds_min_u64**<br>
Select the minimum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in a data share.  Update the data share with the selected value.

<a id="amdgpu_synid_gfx950_op_ds_mskor_b32"></a>

**ds_mskor_b32**<br>
Calculate masked bitwise OR on an unsigned 32-bit integer location in a data share, given mask value and bits to OR in the data registers.

<a id="amdgpu_synid_gfx950_op_ds_mskor_b64"></a>

**ds_mskor_b64**<br>
Calculate masked bitwise OR on an unsigned 64-bit integer location in a data share, given mask value and bits to OR in the data registers.

<a id="amdgpu_synid_gfx950_op_ds_mskor_rtn_b32"></a>

**ds_mskor_rtn_b32**<br>
Calculate masked bitwise OR on an unsigned 32-bit integer location in a data share, given mask value and bits to OR in the data registers.

<a id="amdgpu_synid_gfx950_op_ds_mskor_rtn_b64"></a>

**ds_mskor_rtn_b64**<br>
Calculate masked bitwise OR on an unsigned 64-bit integer location in a data share, given mask value and bits to OR in the data registers.

<a id="amdgpu_synid_gfx950_op_ds_nop"></a>

**ds_nop**<br>
Do nothing.

<a id="amdgpu_synid_gfx950_op_ds_or_b32"></a>

**ds_or_b32**<br>
Calculate bitwise OR given two unsigned 32-bit integer values stored in the data register and a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_or_b64"></a>

**ds_or_b64**<br>
Calculate bitwise OR given two unsigned 64-bit integer values stored in the data register and a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_or_rtn_b32"></a>

**ds_or_rtn_b32**<br>
Calculate bitwise OR given two unsigned 32-bit integer values stored in the data register and a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_or_rtn_b64"></a>

**ds_or_rtn_b64**<br>
Calculate bitwise OR given two unsigned 64-bit integer values stored in the data register and a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_permute_b32"></a>

**ds_permute_b32**<br>
Forward permute.  This does not access LDS memory and may be called even if no LDS memory is allocated to the wave.  It uses LDS to implement an arbitrary swizzle across threads in a wavefront.  Note the address passed in is the thread ID multiplied by 4.  If multiple sources map to the same destination lane, standard LDS arbitration rules determine which write wins.  See also DS_BPERMUTE_B32.

<a id="amdgpu_synid_gfx950_op_ds_pk_add_bf16"></a>

**ds_pk_add_bf16**<br>
Add a packed 2-component BF16 float value in the data register to a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_pk_add_f16"></a>

**ds_pk_add_f16**<br>
Add a packed 2-component half-precision float value in the data register to a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_pk_add_rtn_bf16"></a>

**ds_pk_add_rtn_bf16**<br>
Add a packed 2-component BF16 float value in the data register to a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_pk_add_rtn_f16"></a>

**ds_pk_add_rtn_f16**<br>
Add a packed 2-component half-precision float value in the data register to a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read2_b32"></a>

**ds_read2_b32**<br>
Load 32 bits of data from one location in a data share and then 32 bits of data from a second location in a data share and store the results into a 64-bit vector register.

<a id="amdgpu_synid_gfx950_op_ds_read2_b64"></a>

**ds_read2_b64**<br>
Load 64 bits of data from one location in a data share and then 64 bits of data from a second location in a data share and store the results into a 128-bit vector register.

<a id="amdgpu_synid_gfx950_op_ds_read2st64_b32"></a>

**ds_read2st64_b32**<br>
Load 32 bits of data from one location in a data share and then 32 bits of data from a second location in a data share and store the results into a 64-bit vector register. Treat each offset as an index and multiply by a stride of 64 elements (256 bytes) to generate an offset for each DS address.

<a id="amdgpu_synid_gfx950_op_ds_read2st64_b64"></a>

**ds_read2st64_b64**<br>
Load 64 bits of data from one location in a data share and then 64 bits of data from a second location in a data share and store the results into a 128-bit vector register. Treat each offset as an index and multiply by a stride of 64 elements (256 bytes) to generate an offset for each DS address.

<a id="amdgpu_synid_gfx950_op_ds_read_addtid_b32"></a>

**ds_read_addtid_b32**<br>
Load 32 bits of data from a data share into a vector register.  The memory base address is provided as an immediate value and the lane ID is used as an offset.

<a id="amdgpu_synid_gfx950_op_ds_read_b128"></a>

**ds_read_b128**<br>
Load 128 bits of data from a data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_b32"></a>

**ds_read_b32**<br>
Load 32 bits of data from a data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_b64"></a>

**ds_read_b64**<br>
Load 64 bits of data from a data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_b64_tr_b16"></a>

**ds_read_b64_tr_b16**<br>
Read 64 bits of data per lane from data share.  Interpret the data as a matrix with 16 bit elements and transpose the matrix.  Store the result into vector registers.

<a id="amdgpu_synid_gfx950_op_ds_read_b64_tr_b4"></a>

**ds_read_b64_tr_b4**<br>
Read 64 bits of data per lane from data share.  Interpret the data as a matrix with 4 bit elements and transpose the matrix.  Store the result into vector registers.

<a id="amdgpu_synid_gfx950_op_ds_read_b64_tr_b8"></a>

**ds_read_b64_tr_b8**<br>
Read 64 bits of data per lane from data share.  Interpret the data as a matrix with 8 bit elements and transpose the matrix.  Store the result into vector registers.

<a id="amdgpu_synid_gfx950_op_ds_read_b96"></a>

**ds_read_b96**<br>
Load 96 bits of data from a data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_b96_tr_b6"></a>

**ds_read_b96_tr_b6**<br>
Read 96 bits of data per lane from data share.  Interpret the data as a matrix with 6 bit elements and transpose the matrix.  Store the result into vector registers.

<a id="amdgpu_synid_gfx950_op_ds_read_i16"></a>

**ds_read_i16**<br>
Load 16 bits of signed data from a data share, sign extend to 32 bits and store the result into  a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_i8"></a>

**ds_read_i8**<br>
Load 8 bits of signed data from a data share, sign extend to 32 bits and store the result into  a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_i8_d16"></a>

**ds_read_i8_d16**<br>
Load 8 bits of signed data from a data share, sign extend to 16 bits and store the result into the low 16 bits of a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_i8_d16_hi"></a>

**ds_read_i8_d16_hi**<br>
Load 8 bits of signed data from a data share, sign extend to 16 bits and store the result into the high 16 bits of a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_u16"></a>

**ds_read_u16**<br>
Load 16 bits of unsigned data from a data share, zero extend to 32 bits and store the result into  a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_u16_d16"></a>

**ds_read_u16_d16**<br>
Load 16 bits of unsigned data from a data share and store the result into the low 16 bits of a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_u16_d16_hi"></a>

**ds_read_u16_d16_hi**<br>
Load 16 bits of unsigned data from a data share and store the result into the high 16 bits of a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_u8"></a>

**ds_read_u8**<br>
Load 8 bits of unsigned data from a data share, zero extend to 32 bits and store the result into  a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_u8_d16"></a>

**ds_read_u8_d16**<br>
Load 8 bits of unsigned data from a data share, zero extend to 16 bits and store the result into the low 16 bits of a vector register.

<a id="amdgpu_synid_gfx950_op_ds_read_u8_d16_hi"></a>

**ds_read_u8_d16_hi**<br>
Load 8 bits of unsigned data from a data share, zero extend to 16 bits and store the result into the high 16 bits of a vector register.

<a id="amdgpu_synid_gfx950_op_ds_rsub_rtn_u32"></a>

**ds_rsub_rtn_u32**<br>
Subtract an unsigned 32-bit integer value stored in a location in a data share from a value stored in the data register. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_rsub_rtn_u64"></a>

**ds_rsub_rtn_u64**<br>
Subtract an unsigned 64-bit integer value stored in a location in a data share from a value stored in the data register. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_rsub_u32"></a>

**ds_rsub_u32**<br>
Subtract an unsigned 32-bit integer value stored in a location in a data share from a value stored in the data register.

<a id="amdgpu_synid_gfx950_op_ds_rsub_u64"></a>

**ds_rsub_u64**<br>
Subtract an unsigned 64-bit integer value stored in a location in a data share from a value stored in the data register.

<a id="amdgpu_synid_gfx950_op_ds_sub_rtn_u32"></a>

**ds_sub_rtn_u32**<br>
Subtract an unsigned 32-bit integer value stored in the data register from a value stored in a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_sub_rtn_u64"></a>

**ds_sub_rtn_u64**<br>
Subtract an unsigned 64-bit integer value stored in the data register from a value stored in a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_sub_u32"></a>

**ds_sub_u32**<br>
Subtract an unsigned 32-bit integer value stored in the data register from a value stored in a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_sub_u64"></a>

**ds_sub_u64**<br>
Subtract an unsigned 64-bit integer value stored in the data register from a value stored in a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_swizzle_b32"></a>

**ds_swizzle_b32**<br>
Dword swizzle, no data is written to LDS memory.\fSwizzles input thread data based on offset mask and returns; note does not read or write the DS memory banks.\fNote that reading from an invalid thread results in 0x0.\fThis opcode supports two specific modes, FFT and rotate, plus two basic modes which swizzle in groups of 4 or 32 consecutive threads.\fThe FFT mode (offset >= 0xe000) swizzles the input based on offset[4:0] to support FFT calculation.  Example swizzles using input {1, 2, ...  20} are:\f@code Offset[4:0]: Swizzle\n 0x00: {1,11,9,19,5,15,d,1d,3,13,b,1b,7,17,f,1f,2,12,a,1a,6,16,e,1e,4,14,c,1c,8,18,10,20}\n 0x10: {1,9,5,d,3,b,7,f,2,a,6,e,4,c,8,10,11,19,15,1d,13,1b,17,1f,12,1a,16,1e,14,1c,18,20}\n 0x1f: No swizzle @text\fThe rotate mode (offset >= 0xc000 and offset < 0xe000) rotates the input either left (offset[10] == 0) or right (offset[10] == 1) a number of threads equal to offset[9:5].  The rotate mode also uses a mask value which can alter the rotate result.  For example, mask == 1 swaps the odd threads across every other even thread (rotate left), or even threads across every other odd thread (rotate right).\f@code Offset[9:5]: Swizzle\n 0x01, mask=0, rotate left: {2,3,4,5,6,7,8,9,a,b,c,d,e,f,10,11,12,13,14,15,16,17,18,19,1a,1b,1c,1d,1e,1f,20,1}\n 0x01, mask=0, rotate right: {20,1,2,3,4,5,6,7,8,9,a,b,c,d,e,f,10,11,12,13,14,15,16,17,18,19,1a,1b,1c,1d,1e,1f}\n 0x01, mask=1, rotate left: {1,4,3,6,5,8,7,a,9,c,b,e,d,10,f,12,11,14,13,16,15,18,17,1a,19,1c,1b,1e,1d,20,1f,2}\n 0x01, mask=1, rotate right: {1f,2,1,4,3,6,5,8,7,a,9,c,b,e,d,10,f,12,11,14,13,16,15,18,17,1a,19,1c,1b,1e,1d,20} @text\fIf offset < 0xc000, one of the basic swizzle modes is used based on offset[15].  If offset[15] == 1, groups of 4 consecutive threads are swizzled together.  If offset[15] == 0, all 32 threads are swizzled together.  The first basic swizzle mode (when offset[15] == 1) allows full data sharing between a group of 4 consecutive threads.  Any thread within the group of 4 can get data from any other thread within the group of 4, specified by the corresponding offset bits --- [1:0] for the first thread, [3:2] for the second thread, [5:4] for the third thread, [7:6] for the fourth thread.  Note that the offset bits apply to all groups of 4 within a wavefront; thus if offset[1:0] == 1, then thread0 grabs thread1, thread4 grabs thread5, etc.\fThe second basic swizzle mode (when offset[15] == 0) allows limited data sharing between 32 consecutive threads.  In this case, the offset is used to specify a 5-bit xor-mask, 5-bit or-mask, and 5-bit and-mask used to generate a thread mapping. Note that the offset bits apply to each group of 32 within a wavefront.  The details of the thread mapping are listed below. Some example usages:\fSWAPX16 : xor_mask = 0x10, or_mask = 0x00, and_mask = 0x1f\fSWAPX8 : xor_mask = 0x08, or_mask = 0x00, and_mask = 0x1f\fSWAPX4 : xor_mask = 0x04, or_mask = 0x00, and_mask = 0x1f\fSWAPX2 : xor_mask = 0x02, or_mask = 0x00, and_mask = 0x1f\fSWAPX1 : xor_mask = 0x01, or_mask = 0x00, and_mask = 0x1f\fREVERSEX32 : xor_mask = 0x1f, or_mask = 0x00, and_mask = 0x1f\fREVERSEX16 : xor_mask = 0x0f, or_mask = 0x00, and_mask = 0x1f\fREVERSEX8 : xor_mask = 0x07, or_mask = 0x00, and_mask = 0x1f\fREVERSEX4 : xor_mask = 0x03, or_mask = 0x00, and_mask = 0x1f\fREVERSEX2 : xor_mask = 0x01 or_mask = 0x00, and_mask = 0x1f\fBCASTX32: xor_mask = 0x00, or_mask = thread, and_mask = 0x00\fBCASTX16: xor_mask = 0x00, or_mask = thread, and_mask = 0x10\fBCASTX8: xor_mask = 0x00, or_mask = thread, and_mask = 0x18\fBCASTX4: xor_mask = 0x00, or_mask = thread, and_mask = 0x1c\fBCASTX2: xor_mask = 0x00, or_mask = thread, and_mask = 0x1e\fPseudocode follows:\f@code\C offset = offset1:offset0;\n\n  if (offset >= 0xe000) {\n \t// FFT decomposition\n \tmask = offset[4:0];\n \tfor (i = 0; i < 64; i++) {\n \t\tj = reverse_bits(i & 0x1f);\n \t\tj = (j >> count_ones(mask));\n \t\tj |= (i & mask);\n \t\tj |= i & 0x20;\n \t\tthread_out[i] = thread_valid[j] ? thread_in[j] : 0;\n \t}\C  } elsif (offset >= 0xc000) {\n \t// rotate\n \trotate = offset[9:5];\n \tmask = offset[4:0];\n \tif (offset[10]) {\n \t\trotate = -rotate;\n \t}\n \tfor (i = 0; i < 64; i++) {\n \t\tj = (i & mask) | ((i + rotate) & ~mask);\n \t\tj |= i & 0x20;\n \t\tthread_out[i] = thread_valid[j] ? thread_in[j] : 0;\n \t}\C  } elsif (offset[15]) {\n \t// full data sharing within 4 consecutive threads\n \tfor (i = 0; i < 64; i+=4) {\n \t\tthread_out[i+0] = thread_valid[i+offset[1:0]]?thread_in[i+offset[1:0]]:0;\n \t\tthread_out[i+1] = thread_valid[i+offset[3:2]]?thread_in[i+offset[3:2]]:0;\n \t\tthread_out[i+2] = thread_valid[i+offset[5:4]]?thread_in[i+offset[5:4]]:0;\n \t\tthread_out[i+3] = thread_valid[i+offset[7:6]]?thread_in[i+offset[7:6]]:0;\n \t}\C  } else { // offset[15] == 0\n \t// limited data sharing within 32 consecutive threads\n \txor_mask = offset[14:10];\n \tor_mask = offset[9:5];\n \tand_mask = offset[4:0];\n \tfor (i = 0; i < 64; i++) {\n \t\tj = (((i & 0x1f) & and_mask) | or_mask) ^ xor_mask;\n \t\tj |= (i & 0x20); // which group of 32\n \t\tthread_out[i] = thread_valid[j] ? thread_in[j] : 0;\n \t}\n }\C

<a id="amdgpu_synid_gfx950_op_ds_wrap_rtn_b32"></a>

**ds_wrap_rtn_b32**<br>
Given a minuend from a location in data share and a subtrahend from a vector register, subtract the two values <i>iff</i> the result is nonnegative; otherwise add a value from a second vector register to the memory location.  This calculation provides flexible wraparound semantics for subtraction.

<a id="amdgpu_synid_gfx950_op_ds_write2_b32"></a>

**ds_write2_b32**<br>
Store 32 bits of data from one vector input register and then 32 bits of data from a second vector input register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_write2_b64"></a>

**ds_write2_b64**<br>
Store 64 bits of data from one vector input register and then 64 bits of data from a second vector input register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_write2st64_b32"></a>

**ds_write2st64_b32**<br>
Store 32 bits of data from one vector input register and then 32 bits of data from a second vector input register into a data share. Treat each offset as an index and multiply by a stride of 64 elements (256 bytes) to generate an offset for each DS address.

<a id="amdgpu_synid_gfx950_op_ds_write2st64_b64"></a>

**ds_write2st64_b64**<br>
Store 64 bits of data from one vector input register and then 64 bits of data from a second vector input register into a data share. Treat each offset as an index and multiply by a stride of 64 elements (256 bytes) to generate an offset for each DS address.

<a id="amdgpu_synid_gfx950_op_ds_write_addtid_b32"></a>

**ds_write_addtid_b32**<br>
Store 32 bits of data from a vector input register into a data share.  The memory base address is provided as an immediate value and the lane ID is used as an offset.

<a id="amdgpu_synid_gfx950_op_ds_write_b128"></a>

**ds_write_b128**<br>
Store 128 bits of data from a vector input register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_write_b16"></a>

**ds_write_b16**<br>
Store 16 bits of data from  a vector register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_write_b16_d16_hi"></a>

**ds_write_b16_d16_hi**<br>
Store 16 bits of data from the high bits of a vector register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_write_b32"></a>

**ds_write_b32**<br>
Store 32 bits of data from a vector input register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_write_b64"></a>

**ds_write_b64**<br>
Store 64 bits of data from a vector input register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_write_b8"></a>

**ds_write_b8**<br>
Store 8 bits of data from  a vector register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_write_b8_d16_hi"></a>

**ds_write_b8_d16_hi**<br>
Store 8 bits of data from the high bits of a vector register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_write_b96"></a>

**ds_write_b96**<br>
Store 96 bits of data from a vector input register into a data share.

<a id="amdgpu_synid_gfx950_op_ds_wrxchg2_rtn_b32"></a>

**ds_wrxchg2_rtn_b32**<br>
Swap two unsigned 32-bit integer values in the data registers with two locations in a data share.

<a id="amdgpu_synid_gfx950_op_ds_wrxchg2_rtn_b64"></a>

**ds_wrxchg2_rtn_b64**<br>
Swap two unsigned 64-bit integer values in the data registers with two locations in a data share.

<a id="amdgpu_synid_gfx950_op_ds_wrxchg2st64_rtn_b32"></a>

**ds_wrxchg2st64_rtn_b32**<br>
Swap two unsigned 32-bit integer values in the data registers with two locations in a data share. Treat each offset as an index and multiply by a stride of 64 elements (256 bytes) to generate an offset for each DS address.

<a id="amdgpu_synid_gfx950_op_ds_wrxchg2st64_rtn_b64"></a>

**ds_wrxchg2st64_rtn_b64**<br>
Swap two unsigned 64-bit integer values in the data registers with two locations in a data share. Treat each offset as an index and multiply by a stride of 64 elements (256 bytes) to generate an offset for each DS address.

<a id="amdgpu_synid_gfx950_op_ds_wrxchg_rtn_b32"></a>

**ds_wrxchg_rtn_b32**<br>
Swap an unsigned 32-bit integer value in the data register with a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_wrxchg_rtn_b64"></a>

**ds_wrxchg_rtn_b64**<br>
Swap an unsigned 64-bit integer value in the data register with a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_xor_b32"></a>

**ds_xor_b32**<br>
Calculate bitwise XOR given two unsigned 32-bit integer values stored in the data register and a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_xor_b64"></a>

**ds_xor_b64**<br>
Calculate bitwise XOR given two unsigned 64-bit integer values stored in the data register and a location in a data share.

<a id="amdgpu_synid_gfx950_op_ds_xor_rtn_b32"></a>

**ds_xor_rtn_b32**<br>
Calculate bitwise XOR given two unsigned 32-bit integer values stored in the data register and a location in a data share. Store the original value from data share into a vector register.

<a id="amdgpu_synid_gfx950_op_ds_xor_rtn_b64"></a>

**ds_xor_rtn_b64**<br>
Calculate bitwise XOR given two unsigned 64-bit integer values stored in the data register and a location in a data share. Store the original value from data share into a vector register.

## FLAT

<a id="amdgpu_synid_gfx950_op_flat_atomic_add"></a>

**flat_atomic_add**<br>
Add two unsigned 32-bit integer values stored in the data register and a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_add_f32"></a>

**flat_atomic_add_f32**<br>
Add a single-precision float value in the data register to a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_add_f64"></a>

**flat_atomic_add_f64**<br>
Add a double-precision float value in the data register to a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_add_x2"></a>

**flat_atomic_add_x2**<br>
Add two unsigned 64-bit integer values stored in the data register and a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_and"></a>

**flat_atomic_and**<br>
Calculate bitwise AND given two unsigned 32-bit integer values stored in the data register and a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_and_x2"></a>

**flat_atomic_and_x2**<br>
Calculate bitwise AND given two unsigned 64-bit integer values stored in the data register and a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_cmpswap"></a>

**flat_atomic_cmpswap**<br>
Compare two unsigned 32-bit integer values stored in the data comparison register and a location in the flat aperture.  Modify the memory location with a value in the data source register iff the comparison is equal. Store the original value from flat aperture into a vector register iff the SC0 bit is set. @text\fNOTE: RETURN_DATA[1] is not modified.

<a id="amdgpu_synid_gfx950_op_flat_atomic_cmpswap_x2"></a>

**flat_atomic_cmpswap_x2**<br>
Compare two unsigned 64-bit integer values stored in the data comparison register and a location in the flat aperture.  Modify the memory location with a value in the data source register iff the comparison is equal. Store the original value from flat aperture into a vector register iff the SC0 bit is set. @text\fNOTE: RETURN_DATA[2:3] is not modified.

<a id="amdgpu_synid_gfx950_op_flat_atomic_dec"></a>

**flat_atomic_dec**<br>
Decrement an unsigned 32-bit integer value from a location in the flat aperture with wraparound to a value in the data register if the decrement yields a negative value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_dec_x2"></a>

**flat_atomic_dec_x2**<br>
Decrement an unsigned 64-bit integer value from a location in the flat aperture with wraparound to a value in the data register if the decrement yields a negative value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_inc"></a>

**flat_atomic_inc**<br>
Increment an unsigned 32-bit integer value from a location in the flat aperture with wraparound to 0 if the value exceeds a value in the data register. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_inc_x2"></a>

**flat_atomic_inc_x2**<br>
Increment an unsigned 64-bit integer value from a location in the flat aperture with wraparound to 0 if the value exceeds a value in the data register. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_max_f64"></a>

**flat_atomic_max_f64**<br>
Select the maximum of two double-precision float inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_min_f64"></a>

**flat_atomic_min_f64**<br>
Select the minimum of two double-precision float inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_or"></a>

**flat_atomic_or**<br>
Calculate bitwise OR given two unsigned 32-bit integer values stored in the data register and a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_or_x2"></a>

**flat_atomic_or_x2**<br>
Calculate bitwise OR given two unsigned 64-bit integer values stored in the data register and a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_pk_add_bf16"></a>

**flat_atomic_pk_add_bf16**<br>
Add a packed 2-component BF16 float value in the data register to a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_pk_add_f16"></a>

**flat_atomic_pk_add_f16**<br>
Add a packed 2-component half-precision float value in the data register to a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_smax"></a>

**flat_atomic_smax**<br>
Select the maximum of two signed 32-bit integer inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_smax_x2"></a>

**flat_atomic_smax_x2**<br>
Select the maximum of two signed 64-bit integer inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_smin"></a>

**flat_atomic_smin**<br>
Select the minimum of two signed 32-bit integer inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_smin_x2"></a>

**flat_atomic_smin_x2**<br>
Select the minimum of two signed 64-bit integer inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_sub"></a>

**flat_atomic_sub**<br>
Subtract an unsigned 32-bit integer value stored in the data register from a value stored in a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_sub_x2"></a>

**flat_atomic_sub_x2**<br>
Subtract an unsigned 64-bit integer value stored in the data register from a value stored in a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_swap"></a>

**flat_atomic_swap**<br>
Swap an unsigned 32-bit integer value in the data register with a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_swap_x2"></a>

**flat_atomic_swap_x2**<br>
Swap an unsigned 64-bit integer value in the data register with a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_umax"></a>

**flat_atomic_umax**<br>
Select the maximum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_umax_x2"></a>

**flat_atomic_umax_x2**<br>
Select the maximum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_umin"></a>

**flat_atomic_umin**<br>
Select the minimum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_umin_x2"></a>

**flat_atomic_umin_x2**<br>
Select the minimum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in the flat aperture.  Update the flat aperture with the selected value. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_xor"></a>

**flat_atomic_xor**<br>
Calculate bitwise XOR given two unsigned 32-bit integer values stored in the data register and a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_atomic_xor_x2"></a>

**flat_atomic_xor_x2**<br>
Calculate bitwise XOR given two unsigned 64-bit integer values stored in the data register and a location in the flat aperture. Store the original value from flat aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_flat_load_dword"></a>

**flat_load_dword**<br>
Load 32 bits of data from the flat aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_dwordx2"></a>

**flat_load_dwordx2**<br>
Load 64 bits of data from the flat aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_dwordx3"></a>

**flat_load_dwordx3**<br>
Load 96 bits of data from the flat aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_dwordx4"></a>

**flat_load_dwordx4**<br>
Load 128 bits of data from the flat aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_sbyte"></a>

**flat_load_sbyte**<br>
Load 8 bits of signed data from the flat aperture, sign extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_sbyte_d16"></a>

**flat_load_sbyte_d16**<br>
Load 8 bits of signed data from the flat aperture, sign extend to 16 bits and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_sbyte_d16_hi"></a>

**flat_load_sbyte_d16_hi**<br>
Load 8 bits of signed data from the flat aperture, sign extend to 16 bits and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_short_d16"></a>

**flat_load_short_d16**<br>
Load 16 bits of unsigned data from the flat aperture and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_short_d16_hi"></a>

**flat_load_short_d16_hi**<br>
Load 16 bits of unsigned data from the flat aperture and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_sshort"></a>

**flat_load_sshort**<br>
Load 16 bits of signed data from the flat aperture, sign extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_ubyte"></a>

**flat_load_ubyte**<br>
Load 8 bits of unsigned data from the flat aperture, zero extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_ubyte_d16"></a>

**flat_load_ubyte_d16**<br>
Load 8 bits of unsigned data from the flat aperture, zero extend to 16 bits and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_ubyte_d16_hi"></a>

**flat_load_ubyte_d16_hi**<br>
Load 8 bits of unsigned data from the flat aperture, zero extend to 16 bits and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_flat_load_ushort"></a>

**flat_load_ushort**<br>
Load 16 bits of unsigned data from the flat aperture, zero extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_flat_store_byte"></a>

**flat_store_byte**<br>
Store 8 bits of data from a vector register into the flat aperture.

<a id="amdgpu_synid_gfx950_op_flat_store_byte_d16_hi"></a>

**flat_store_byte_d16_hi**<br>
Store 8 bits of data from the high 16 bits of a 32-bit vector register into the flat aperture.

<a id="amdgpu_synid_gfx950_op_flat_store_dword"></a>

**flat_store_dword**<br>
Store 32 bits of data from vector input registers into the flat aperture.

<a id="amdgpu_synid_gfx950_op_flat_store_dwordx2"></a>

**flat_store_dwordx2**<br>
Store 64 bits of data from vector input registers into the flat aperture.

<a id="amdgpu_synid_gfx950_op_flat_store_dwordx3"></a>

**flat_store_dwordx3**<br>
Store 96 bits of data from vector input registers into the flat aperture.

<a id="amdgpu_synid_gfx950_op_flat_store_dwordx4"></a>

**flat_store_dwordx4**<br>
Store 128 bits of data from vector input registers into the flat aperture.

<a id="amdgpu_synid_gfx950_op_flat_store_short"></a>

**flat_store_short**<br>
Store 16 bits of data from a vector register into the flat aperture.

<a id="amdgpu_synid_gfx950_op_flat_store_short_d16_hi"></a>

**flat_store_short_d16_hi**<br>
Store 16 bits of data from the high 16 bits of a 32-bit vector register into the flat aperture.

## FLAT_GLBL

<a id="amdgpu_synid_gfx950_op_global_atomic_add"></a>

**global_atomic_add**<br>
Add two unsigned 32-bit integer values stored in the data register and a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_add_f32"></a>

**global_atomic_add_f32**<br>
Add a single-precision float value in the data register to a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_add_f64"></a>

**global_atomic_add_f64**<br>
Add a double-precision float value in the data register to a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_add_x2"></a>

**global_atomic_add_x2**<br>
Add two unsigned 64-bit integer values stored in the data register and a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_and"></a>

**global_atomic_and**<br>
Calculate bitwise AND given two unsigned 32-bit integer values stored in the data register and a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_and_x2"></a>

**global_atomic_and_x2**<br>
Calculate bitwise AND given two unsigned 64-bit integer values stored in the data register and a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_cmpswap"></a>

**global_atomic_cmpswap**<br>
Compare two unsigned 32-bit integer values stored in the data comparison register and a location in the global aperture.  Modify the memory location with a value in the data source register iff the comparison is equal. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_cmpswap_x2"></a>

**global_atomic_cmpswap_x2**<br>
Compare two unsigned 64-bit integer values stored in the data comparison register and a location in the global aperture.  Modify the memory location with a value in the data source register iff the comparison is equal. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_dec"></a>

**global_atomic_dec**<br>
Decrement an unsigned 32-bit integer value from a location in the global aperture with wraparound to a value in the data register if the decrement yields a negative value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_dec_x2"></a>

**global_atomic_dec_x2**<br>
Decrement an unsigned 64-bit integer value from a location in the global aperture with wraparound to a value in the data register if the decrement yields a negative value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_inc"></a>

**global_atomic_inc**<br>
Increment an unsigned 32-bit integer value from a location in the global aperture with wraparound to 0 if the value exceeds a value in the data register. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_inc_x2"></a>

**global_atomic_inc_x2**<br>
Increment an unsigned 64-bit integer value from a location in the global aperture with wraparound to 0 if the value exceeds a value in the data register. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_max_f64"></a>

**global_atomic_max_f64**<br>
Select the maximum of two double-precision float inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_min_f64"></a>

**global_atomic_min_f64**<br>
Select the minimum of two double-precision float inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_or"></a>

**global_atomic_or**<br>
Calculate bitwise OR given two unsigned 32-bit integer values stored in the data register and a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_or_x2"></a>

**global_atomic_or_x2**<br>
Calculate bitwise OR given two unsigned 64-bit integer values stored in the data register and a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_pk_add_bf16"></a>

**global_atomic_pk_add_bf16**<br>
Add a packed 2-component BF16 float value in the data register to a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_pk_add_f16"></a>

**global_atomic_pk_add_f16**<br>
Add a packed 2-component half-precision float value in the data register to a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_smax"></a>

**global_atomic_smax**<br>
Select the maximum of two signed 32-bit integer inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_smax_x2"></a>

**global_atomic_smax_x2**<br>
Select the maximum of two signed 64-bit integer inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_smin"></a>

**global_atomic_smin**<br>
Select the minimum of two signed 32-bit integer inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_smin_x2"></a>

**global_atomic_smin_x2**<br>
Select the minimum of two signed 64-bit integer inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_sub"></a>

**global_atomic_sub**<br>
Subtract an unsigned 32-bit integer value stored in the data register from a value stored in a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_sub_x2"></a>

**global_atomic_sub_x2**<br>
Subtract an unsigned 64-bit integer value stored in the data register from a value stored in a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_swap"></a>

**global_atomic_swap**<br>
Swap an unsigned 32-bit integer value in the data register with a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_swap_x2"></a>

**global_atomic_swap_x2**<br>
Swap an unsigned 64-bit integer value in the data register with a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_umax"></a>

**global_atomic_umax**<br>
Select the maximum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_umax_x2"></a>

**global_atomic_umax_x2**<br>
Select the maximum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_umin"></a>

**global_atomic_umin**<br>
Select the minimum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_umin_x2"></a>

**global_atomic_umin_x2**<br>
Select the minimum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in the global aperture.  Update the global aperture with the selected value. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_xor"></a>

**global_atomic_xor**<br>
Calculate bitwise XOR given two unsigned 32-bit integer values stored in the data register and a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_atomic_xor_x2"></a>

**global_atomic_xor_x2**<br>
Calculate bitwise XOR given two unsigned 64-bit integer values stored in the data register and a location in the global aperture. Store the original value from global aperture into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_global_load_dword"></a>

**global_load_dword**<br>
Load 32 bits of data from the global aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_global_load_dwordx2"></a>

**global_load_dwordx2**<br>
Load 64 bits of data from the global aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_global_load_dwordx3"></a>

**global_load_dwordx3**<br>
Load 96 bits of data from the global aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_global_load_dwordx4"></a>

**global_load_dwordx4**<br>
Load 128 bits of data from the global aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_global_load_lds_dword"></a>

**global_load_lds_dword**<br>
Load 32 bits of untyped data from the global aperture and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_global_load_lds_dwordx3"></a>

**global_load_lds_dwordx3**<br>
Untyped buffer load 3 dwords, store result into data share.

<a id="amdgpu_synid_gfx950_op_global_load_lds_dwordx4"></a>

**global_load_lds_dwordx4**<br>
Untyped buffer load 4 dwords, store result into data share.

<a id="amdgpu_synid_gfx950_op_global_load_lds_sbyte"></a>

**global_load_lds_sbyte**<br>
Load 8 bits of untyped data from the global aperture, sign extend to 32 bits and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_global_load_lds_sshort"></a>

**global_load_lds_sshort**<br>
Load 16 bits of untyped data from the global aperture, sign extend to 32 bits and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_global_load_lds_ubyte"></a>

**global_load_lds_ubyte**<br>
Load 8 bits of untyped data from the global aperture, zero extend to 32 bits and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_global_load_lds_ushort"></a>

**global_load_lds_ushort**<br>
Load 16 bits of untyped data from the global aperture, zero extend to 32 bits and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_global_load_sbyte"></a>

**global_load_sbyte**<br>
Load 8 bits of signed data from the global aperture, sign extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_global_load_sbyte_d16"></a>

**global_load_sbyte_d16**<br>
Load 8 bits of signed data from the global aperture, sign extend to 16 bits and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_global_load_sbyte_d16_hi"></a>

**global_load_sbyte_d16_hi**<br>
Load 8 bits of signed data from the global aperture, sign extend to 16 bits and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_global_load_short_d16"></a>

**global_load_short_d16**<br>
Load 16 bits of unsigned data from the global aperture and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_global_load_short_d16_hi"></a>

**global_load_short_d16_hi**<br>
Load 16 bits of unsigned data from the global aperture and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_global_load_sshort"></a>

**global_load_sshort**<br>
Load 16 bits of signed data from the global aperture, sign extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_global_load_ubyte"></a>

**global_load_ubyte**<br>
Load 8 bits of unsigned data from the global aperture, zero extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_global_load_ubyte_d16"></a>

**global_load_ubyte_d16**<br>
Load 8 bits of unsigned data from the global aperture, zero extend to 16 bits and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_global_load_ubyte_d16_hi"></a>

**global_load_ubyte_d16_hi**<br>
Load 8 bits of unsigned data from the global aperture, zero extend to 16 bits and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_global_load_ushort"></a>

**global_load_ushort**<br>
Load 16 bits of unsigned data from the global aperture, zero extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_global_store_byte"></a>

**global_store_byte**<br>
Store 8 bits of data from a vector register into the global aperture.

<a id="amdgpu_synid_gfx950_op_global_store_byte_d16_hi"></a>

**global_store_byte_d16_hi**<br>
Store 8 bits of data from the high 16 bits of a 32-bit vector register into the global aperture.

<a id="amdgpu_synid_gfx950_op_global_store_dword"></a>

**global_store_dword**<br>
Store 32 bits of data from vector input registers into the global aperture.

<a id="amdgpu_synid_gfx950_op_global_store_dwordx2"></a>

**global_store_dwordx2**<br>
Store 64 bits of data from vector input registers into the global aperture.

<a id="amdgpu_synid_gfx950_op_global_store_dwordx3"></a>

**global_store_dwordx3**<br>
Store 96 bits of data from vector input registers into the global aperture.

<a id="amdgpu_synid_gfx950_op_global_store_dwordx4"></a>

**global_store_dwordx4**<br>
Store 128 bits of data from vector input registers into the global aperture.

<a id="amdgpu_synid_gfx950_op_global_store_short"></a>

**global_store_short**<br>
Store 16 bits of data from a vector register into the global aperture.

<a id="amdgpu_synid_gfx950_op_global_store_short_d16_hi"></a>

**global_store_short_d16_hi**<br>
Store 16 bits of data from the high 16 bits of a 32-bit vector register into the global aperture.

## FLAT_SCRATCH

<a id="amdgpu_synid_gfx950_op_scratch_load_dword"></a>

**scratch_load_dword**<br>
Load 32 bits of data from the scratch aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_dwordx2"></a>

**scratch_load_dwordx2**<br>
Load 64 bits of data from the scratch aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_dwordx3"></a>

**scratch_load_dwordx3**<br>
Load 96 bits of data from the scratch aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_dwordx4"></a>

**scratch_load_dwordx4**<br>
Load 128 bits of data from the scratch aperture into a vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_lds_dword"></a>

**scratch_load_lds_dword**<br>
Load 32 bits of untyped data from the scratch aperture and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_scratch_load_lds_sbyte"></a>

**scratch_load_lds_sbyte**<br>
Load 8 bits of untyped data from the scratch aperture, sign extend to 32 bits and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_scratch_load_lds_sshort"></a>

**scratch_load_lds_sshort**<br>
Load 16 bits of untyped data from the scratch aperture, sign extend to 32 bits and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_scratch_load_lds_ubyte"></a>

**scratch_load_lds_ubyte**<br>
Load 8 bits of untyped data from the scratch aperture, zero extend to 32 bits and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_scratch_load_lds_ushort"></a>

**scratch_load_lds_ushort**<br>
Load 16 bits of untyped data from the scratch aperture, zero extend to 32 bits and store the result into a data share.

<a id="amdgpu_synid_gfx950_op_scratch_load_sbyte"></a>

**scratch_load_sbyte**<br>
Load 8 bits of signed data from the scratch aperture, sign extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_sbyte_d16"></a>

**scratch_load_sbyte_d16**<br>
Load 8 bits of signed data from the scratch aperture, sign extend to 16 bits and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_sbyte_d16_hi"></a>

**scratch_load_sbyte_d16_hi**<br>
Load 8 bits of signed data from the scratch aperture, sign extend to 16 bits and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_short_d16"></a>

**scratch_load_short_d16**<br>
Load 16 bits of unsigned data from the scratch aperture and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_short_d16_hi"></a>

**scratch_load_short_d16_hi**<br>
Load 16 bits of unsigned data from the scratch aperture and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_sshort"></a>

**scratch_load_sshort**<br>
Load 16 bits of signed data from the scratch aperture, sign extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_ubyte"></a>

**scratch_load_ubyte**<br>
Load 8 bits of unsigned data from the scratch aperture, zero extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_ubyte_d16"></a>

**scratch_load_ubyte_d16**<br>
Load 8 bits of unsigned data from the scratch aperture, zero extend to 16 bits and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_ubyte_d16_hi"></a>

**scratch_load_ubyte_d16_hi**<br>
Load 8 bits of unsigned data from the scratch aperture, zero extend to 16 bits and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_scratch_load_ushort"></a>

**scratch_load_ushort**<br>
Load 16 bits of unsigned data from the scratch aperture, zero extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_scratch_store_byte"></a>

**scratch_store_byte**<br>
Store 8 bits of data from a vector register into the scratch aperture.

<a id="amdgpu_synid_gfx950_op_scratch_store_byte_d16_hi"></a>

**scratch_store_byte_d16_hi**<br>
Store 8 bits of data from the high 16 bits of a 32-bit vector register into the scratch aperture.

<a id="amdgpu_synid_gfx950_op_scratch_store_dword"></a>

**scratch_store_dword**<br>
Store 32 bits of data from vector input registers into the scratch aperture.

<a id="amdgpu_synid_gfx950_op_scratch_store_dwordx2"></a>

**scratch_store_dwordx2**<br>
Store 64 bits of data from vector input registers into the scratch aperture.

<a id="amdgpu_synid_gfx950_op_scratch_store_dwordx3"></a>

**scratch_store_dwordx3**<br>
Store 96 bits of data from vector input registers into the scratch aperture.

<a id="amdgpu_synid_gfx950_op_scratch_store_dwordx4"></a>

**scratch_store_dwordx4**<br>
Store 128 bits of data from vector input registers into the scratch aperture.

<a id="amdgpu_synid_gfx950_op_scratch_store_short"></a>

**scratch_store_short**<br>
Store 16 bits of data from a vector register into the scratch aperture.

<a id="amdgpu_synid_gfx950_op_scratch_store_short_d16_hi"></a>

**scratch_store_short_d16_hi**<br>
Store 16 bits of data from the high 16 bits of a 32-bit vector register into the scratch aperture.

## MTBUF

<a id="amdgpu_synid_gfx950_op_tbuffer_load_format_d16_x"></a>

**tbuffer_load_format_d16_x**<br>
Load 1-component formatted data from a buffer surface, convert the data to packed 16 bit integral or floating point format, then store the result into a vector register.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_load_format_d16_xy"></a>

**tbuffer_load_format_d16_xy**<br>
Load 2-component formatted data from a buffer surface, convert the data to packed 16 bit integral or floating point format, then store the result into a vector register.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_load_format_d16_xyz"></a>

**tbuffer_load_format_d16_xyz**<br>
Load 3-component formatted data from a buffer surface, convert the data to packed 16 bit integral or floating point format, then store the result into a vector register.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_load_format_d16_xyzw"></a>

**tbuffer_load_format_d16_xyzw**<br>
Load 4-component formatted data from a buffer surface, convert the data to packed 16 bit integral or floating point format, then store the result into a vector register.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_load_format_x"></a>

**tbuffer_load_format_x**<br>
Load 1-component formatted data from a buffer surface, convert the data to 32 bit integral or floating point format, then store the result into a vector register.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_load_format_xy"></a>

**tbuffer_load_format_xy**<br>
Load 2-component formatted data from a buffer surface, convert the data to 32 bit integral or floating point format, then store the result into a vector register.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_load_format_xyz"></a>

**tbuffer_load_format_xyz**<br>
Load 3-component formatted data from a buffer surface, convert the data to 32 bit integral or floating point format, then store the result into a vector register.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_load_format_xyzw"></a>

**tbuffer_load_format_xyzw**<br>
Load 4-component formatted data from a buffer surface, convert the data to 32 bit integral or floating point format, then store the result into a vector register.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_store_format_d16_x"></a>

**tbuffer_store_format_d16_x**<br>
Convert 16 bits of data from vector input registers into 1-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_store_format_d16_xy"></a>

**tbuffer_store_format_d16_xy**<br>
Convert 32 bits of data from vector input registers into 2-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_store_format_d16_xyz"></a>

**tbuffer_store_format_d16_xyz**<br>
Convert 48 bits of data from vector input registers into 3-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_store_format_d16_xyzw"></a>

**tbuffer_store_format_d16_xyzw**<br>
Convert 64 bits of data from vector input registers into 4-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_store_format_x"></a>

**tbuffer_store_format_x**<br>
Convert 32 bits of data from vector input registers into 1-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_store_format_xy"></a>

**tbuffer_store_format_xy**<br>
Convert 64 bits of data from vector input registers into 2-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_store_format_xyz"></a>

**tbuffer_store_format_xyz**<br>
Convert 96 bits of data from vector input registers into 3-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_tbuffer_store_format_xyzw"></a>

**tbuffer_store_format_xyzw**<br>
Convert 128 bits of data from vector input registers into 4-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

## MUBUF

<a id="amdgpu_synid_gfx950_op_buffer_atomic_add"></a>

**buffer_atomic_add**<br>
Add two unsigned 32-bit integer values stored in the data register and a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_add_f32"></a>

**buffer_atomic_add_f32**<br>
Add a single-precision float value in the data register to a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_add_f64"></a>

**buffer_atomic_add_f64**<br>
Add a double-precision float value in the data register to a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_add_x2"></a>

**buffer_atomic_add_x2**<br>
Add two unsigned 64-bit integer values stored in the data register and a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_and"></a>

**buffer_atomic_and**<br>
Calculate bitwise AND given two unsigned 32-bit integer values stored in the data register and a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_and_x2"></a>

**buffer_atomic_and_x2**<br>
Calculate bitwise AND given two unsigned 64-bit integer values stored in the data register and a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_cmpswap"></a>

**buffer_atomic_cmpswap**<br>
Compare two unsigned 32-bit integer values stored in the data comparison register and a location in a buffer surface.  Modify the memory location with a value in the data source register iff the comparison is equal. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_cmpswap_x2"></a>

**buffer_atomic_cmpswap_x2**<br>
Compare two unsigned 64-bit integer values stored in the data comparison register and a location in a buffer surface.  Modify the memory location with a value in the data source register iff the comparison is equal. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_dec"></a>

**buffer_atomic_dec**<br>
Decrement an unsigned 32-bit integer value from a location in a buffer surface with wraparound to a value in the data register if the decrement yields a negative value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_dec_x2"></a>

**buffer_atomic_dec_x2**<br>
Decrement an unsigned 64-bit integer value from a location in a buffer surface with wraparound to a value in the data register if the decrement yields a negative value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_inc"></a>

**buffer_atomic_inc**<br>
Increment an unsigned 32-bit integer value from a location in a buffer surface with wraparound to 0 if the value exceeds a value in the data register. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_inc_x2"></a>

**buffer_atomic_inc_x2**<br>
Increment an unsigned 64-bit integer value from a location in a buffer surface with wraparound to 0 if the value exceeds a value in the data register. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_max_f64"></a>

**buffer_atomic_max_f64**<br>
Select the maximum of two double-precision float inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_min_f64"></a>

**buffer_atomic_min_f64**<br>
Select the minimum of two double-precision float inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_or"></a>

**buffer_atomic_or**<br>
Calculate bitwise OR given two unsigned 32-bit integer values stored in the data register and a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_or_x2"></a>

**buffer_atomic_or_x2**<br>
Calculate bitwise OR given two unsigned 64-bit integer values stored in the data register and a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_pk_add_bf16"></a>

**buffer_atomic_pk_add_bf16**<br>
Add a packed 2-component BF16 float value in the data register to a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_pk_add_f16"></a>

**buffer_atomic_pk_add_f16**<br>
Add a packed 2-component half-precision float value in the data register to a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_smax"></a>

**buffer_atomic_smax**<br>
Select the maximum of two signed 32-bit integer inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_smax_x2"></a>

**buffer_atomic_smax_x2**<br>
Select the maximum of two signed 64-bit integer inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_smin"></a>

**buffer_atomic_smin**<br>
Select the minimum of two signed 32-bit integer inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_smin_x2"></a>

**buffer_atomic_smin_x2**<br>
Select the minimum of two signed 64-bit integer inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_sub"></a>

**buffer_atomic_sub**<br>
Subtract an unsigned 32-bit integer value stored in the data register from a value stored in a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_sub_x2"></a>

**buffer_atomic_sub_x2**<br>
Subtract an unsigned 64-bit integer value stored in the data register from a value stored in a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_swap"></a>

**buffer_atomic_swap**<br>
Swap an unsigned 32-bit integer value in the data register with a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_swap_x2"></a>

**buffer_atomic_swap_x2**<br>
Swap an unsigned 64-bit integer value in the data register with a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_umax"></a>

**buffer_atomic_umax**<br>
Select the maximum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_umax_x2"></a>

**buffer_atomic_umax_x2**<br>
Select the maximum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_umin"></a>

**buffer_atomic_umin**<br>
Select the minimum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_umin_x2"></a>

**buffer_atomic_umin_x2**<br>
Select the minimum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in a buffer surface.  Update the buffer surface with the selected value. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_xor"></a>

**buffer_atomic_xor**<br>
Calculate bitwise XOR given two unsigned 32-bit integer values stored in the data register and a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_atomic_xor_x2"></a>

**buffer_atomic_xor_x2**<br>
Calculate bitwise XOR given two unsigned 64-bit integer values stored in the data register and a location in a buffer surface. Store the original value from buffer surface into a vector register iff the SC0 bit is set.

<a id="amdgpu_synid_gfx950_op_buffer_inv"></a>

**buffer_inv**<br>
Invalidate CU and/or L2 cache depending on sc0 and sc1 bits.  Returns ACK to shader.

<a id="amdgpu_synid_gfx950_op_buffer_load_dword"></a>

**buffer_load_dword**<br>
Load 32 bits of data from a buffer surface into a vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_dwordx2"></a>

**buffer_load_dwordx2**<br>
Load 64 bits of data from a buffer surface into a vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_dwordx3"></a>

**buffer_load_dwordx3**<br>
Load 96 bits of data from a buffer surface into a vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_dwordx4"></a>

**buffer_load_dwordx4**<br>
Load 128 bits of data from a buffer surface into a vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_format_d16_hi_x"></a>

**buffer_load_format_d16_hi_x**<br>
Load 1-component formatted data from a buffer surface, convert the data to packed 16 bit integral or floating point format, then store the result into the high 16 bits of a 32-bit vector register.  The resource descriptor specifies the data format of the surface.

<a id="amdgpu_synid_gfx950_op_buffer_load_format_d16_x"></a>

**buffer_load_format_d16_x**<br>
Load 1-component formatted data from a buffer surface, convert the data to packed 16 bit integral or floating point format, then store the result into the low 16 bits of a 32-bit vector register.  The resource descriptor specifies the data format of the surface.

<a id="amdgpu_synid_gfx950_op_buffer_load_format_d16_xy"></a>

**buffer_load_format_d16_xy**<br>
Load 2-component formatted data from a buffer surface, convert the data to packed 16 bit integral or floating point format, then store the result into a vector register.  The resource descriptor specifies the data format of the surface.

<a id="amdgpu_synid_gfx950_op_buffer_load_format_d16_xyz"></a>

**buffer_load_format_d16_xyz**<br>
Load 3-component formatted data from a buffer surface, convert the data to packed 16 bit integral or floating point format, then store the result into a vector register.  The resource descriptor specifies the data format of the surface.

<a id="amdgpu_synid_gfx950_op_buffer_load_format_d16_xyzw"></a>

**buffer_load_format_d16_xyzw**<br>
Load 4-component formatted data from a buffer surface, convert the data to packed 16 bit integral or floating point format, then store the result into a vector register.  The resource descriptor specifies the data format of the surface.

<a id="amdgpu_synid_gfx950_op_buffer_load_format_x"></a>

**buffer_load_format_x**<br>
Load 1-component formatted data from a buffer surface, convert the data to 32 bit integral or floating point format, then store the result into a vector register.  The resource descriptor specifies the data format of the surface.

<a id="amdgpu_synid_gfx950_op_buffer_load_format_xy"></a>

**buffer_load_format_xy**<br>
Load 2-component formatted data from a buffer surface, convert the data to 32 bit integral or floating point format, then store the result into a vector register.  The resource descriptor specifies the data format of the surface.

<a id="amdgpu_synid_gfx950_op_buffer_load_format_xyz"></a>

**buffer_load_format_xyz**<br>
Load 3-component formatted data from a buffer surface, convert the data to 32 bit integral or floating point format, then store the result into a vector register.  The resource descriptor specifies the data format of the surface.

<a id="amdgpu_synid_gfx950_op_buffer_load_format_xyzw"></a>

**buffer_load_format_xyzw**<br>
Load 4-component formatted data from a buffer surface, convert the data to 32 bit integral or floating point format, then store the result into a vector register.  The resource descriptor specifies the data format of the surface.

<a id="amdgpu_synid_gfx950_op_buffer_load_sbyte"></a>

**buffer_load_sbyte**<br>
Load 8 bits of signed data from a buffer surface, sign extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_sbyte_d16"></a>

**buffer_load_sbyte_d16**<br>
Load 8 bits of signed data from a buffer surface, sign extend to 16 bits and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_sbyte_d16_hi"></a>

**buffer_load_sbyte_d16_hi**<br>
Load 8 bits of signed data from a buffer surface, sign extend to 16 bits and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_short_d16"></a>

**buffer_load_short_d16**<br>
Load 16 bits of unsigned data from a buffer surface and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_short_d16_hi"></a>

**buffer_load_short_d16_hi**<br>
Load 16 bits of unsigned data from a buffer surface and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_sshort"></a>

**buffer_load_sshort**<br>
Load 16 bits of signed data from a buffer surface, sign extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_ubyte"></a>

**buffer_load_ubyte**<br>
Load 8 bits of unsigned data from a buffer surface, zero extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_ubyte_d16"></a>

**buffer_load_ubyte_d16**<br>
Load 8 bits of unsigned data from a buffer surface, zero extend to 16 bits and store the result into the low 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_ubyte_d16_hi"></a>

**buffer_load_ubyte_d16_hi**<br>
Load 8 bits of unsigned data from a buffer surface, zero extend to 16 bits and store the result into the high 16 bits of a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_buffer_load_ushort"></a>

**buffer_load_ushort**<br>
Load 16 bits of unsigned data from a buffer surface, zero extend to 32 bits and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_buffer_store_byte"></a>

**buffer_store_byte**<br>
Store 8 bits of data from a vector register into a buffer surface.

<a id="amdgpu_synid_gfx950_op_buffer_store_byte_d16_hi"></a>

**buffer_store_byte_d16_hi**<br>
Store 8 bits of data from the high 16 bits of a 32-bit vector register into a buffer surface.

<a id="amdgpu_synid_gfx950_op_buffer_store_dword"></a>

**buffer_store_dword**<br>
Store 32 bits of data from vector input registers into a buffer surface.

<a id="amdgpu_synid_gfx950_op_buffer_store_dwordx2"></a>

**buffer_store_dwordx2**<br>
Store 64 bits of data from vector input registers into a buffer surface.

<a id="amdgpu_synid_gfx950_op_buffer_store_dwordx3"></a>

**buffer_store_dwordx3**<br>
Store 96 bits of data from vector input registers into a buffer surface.

<a id="amdgpu_synid_gfx950_op_buffer_store_dwordx4"></a>

**buffer_store_dwordx4**<br>
Store 128 bits of data from vector input registers into a buffer surface.

<a id="amdgpu_synid_gfx950_op_buffer_store_format_d16_hi_x"></a>

**buffer_store_format_d16_hi_x**<br>
Convert 16 bits of data from the high 16 bits of a 32-bit vector input register into 1-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_buffer_store_format_d16_x"></a>

**buffer_store_format_d16_x**<br>
Convert 16 bits of data from the low 16 bits of a 32-bit vector input register into 1-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_buffer_store_format_d16_xy"></a>

**buffer_store_format_d16_xy**<br>
Convert 32 bits of data from vector input registers into 2-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_buffer_store_format_d16_xyz"></a>

**buffer_store_format_d16_xyz**<br>
Convert 48 bits of data from vector input registers into 3-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_buffer_store_format_d16_xyzw"></a>

**buffer_store_format_d16_xyzw**<br>
Convert 64 bits of data from vector input registers into 4-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_buffer_store_format_x"></a>

**buffer_store_format_x**<br>
Convert 32 bits of data from vector input registers into 1-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_buffer_store_format_xy"></a>

**buffer_store_format_xy**<br>
Convert 64 bits of data from vector input registers into 2-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_buffer_store_format_xyz"></a>

**buffer_store_format_xyz**<br>
Convert 96 bits of data from vector input registers into 3-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_buffer_store_format_xyzw"></a>

**buffer_store_format_xyzw**<br>
Convert 128 bits of data from vector input registers into 4-component formatted data and store the data into a buffer surface.  The instruction specifies the data format of the surface, overriding the resource descriptor.

<a id="amdgpu_synid_gfx950_op_buffer_store_short"></a>

**buffer_store_short**<br>
Store 16 bits of data from a vector register into a buffer surface.

<a id="amdgpu_synid_gfx950_op_buffer_store_short_d16_hi"></a>

**buffer_store_short_d16_hi**<br>
Store 16 bits of data from the high 16 bits of a 32-bit vector register into a buffer surface.

<a id="amdgpu_synid_gfx950_op_buffer_wbl2"></a>

**buffer_wbl2**<br>
Write back L2 cache.  Returns ACK to shader.

## SMEM

<a id="amdgpu_synid_gfx950_op_s_atc_probe"></a>

**s_atc_probe**<br>
Probe or prefetch an address into the scalar data cache.

<a id="amdgpu_synid_gfx950_op_s_atc_probe_buffer"></a>

**s_atc_probe_buffer**<br>
Probe or prefetch an address into the scalar data cache.

<a id="amdgpu_synid_gfx950_op_s_atomic_add"></a>

**s_atomic_add**<br>
Add two unsigned 32-bit integer values stored in the data register and a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_add_x2"></a>

**s_atomic_add_x2**<br>
Add two unsigned 64-bit integer values stored in the data register and a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_and"></a>

**s_atomic_and**<br>
Calculate bitwise AND given two unsigned 32-bit integer values stored in the data register and a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_and_x2"></a>

**s_atomic_and_x2**<br>
Calculate bitwise AND given two unsigned 64-bit integer values stored in the data register and a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_cmpswap"></a>

**s_atomic_cmpswap**<br>
Compare two unsigned 32-bit integer values stored in the data comparison register and a location in the scalar memory.  Modify the memory location with a value in the data source register iff the comparison is equal.

<a id="amdgpu_synid_gfx950_op_s_atomic_cmpswap_x2"></a>

**s_atomic_cmpswap_x2**<br>
Compare two unsigned 64-bit integer values stored in the data comparison register and a location in the scalar memory.  Modify the memory location with a value in the data source register iff the comparison is equal.

<a id="amdgpu_synid_gfx950_op_s_atomic_dec"></a>

**s_atomic_dec**<br>
Decrement an unsigned 32-bit integer value from a location in the scalar memory with wraparound to a value in the data register if the decrement yields a negative value.

<a id="amdgpu_synid_gfx950_op_s_atomic_dec_x2"></a>

**s_atomic_dec_x2**<br>
Decrement an unsigned 64-bit integer value from a location in the scalar memory with wraparound to a value in the data register if the decrement yields a negative value.

<a id="amdgpu_synid_gfx950_op_s_atomic_inc"></a>

**s_atomic_inc**<br>
Increment an unsigned 32-bit integer value from a location in the scalar memory with wraparound to 0 if the value exceeds a value in the data register.

<a id="amdgpu_synid_gfx950_op_s_atomic_inc_x2"></a>

**s_atomic_inc_x2**<br>
Increment an unsigned 64-bit integer value from a location in the scalar memory with wraparound to 0 if the value exceeds a value in the data register.

<a id="amdgpu_synid_gfx950_op_s_atomic_or"></a>

**s_atomic_or**<br>
Calculate bitwise OR given two unsigned 32-bit integer values stored in the data register and a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_or_x2"></a>

**s_atomic_or_x2**<br>
Calculate bitwise OR given two unsigned 64-bit integer values stored in the data register and a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_smax"></a>

**s_atomic_smax**<br>
Select the maximum of two signed 32-bit integer inputs, given two values stored in the data register and a location in the scalar memory.  Update the scalar memory with the selected value.

<a id="amdgpu_synid_gfx950_op_s_atomic_smax_x2"></a>

**s_atomic_smax_x2**<br>
Select the maximum of two signed 64-bit integer inputs, given two values stored in the data register and a location in the scalar memory.  Update the scalar memory with the selected value.

<a id="amdgpu_synid_gfx950_op_s_atomic_smin"></a>

**s_atomic_smin**<br>
Select the minimum of two signed 32-bit integer inputs, given two values stored in the data register and a location in the scalar memory.  Update the scalar memory with the selected value.

<a id="amdgpu_synid_gfx950_op_s_atomic_smin_x2"></a>

**s_atomic_smin_x2**<br>
Select the minimum of two signed 64-bit integer inputs, given two values stored in the data register and a location in the scalar memory.  Update the scalar memory with the selected value.

<a id="amdgpu_synid_gfx950_op_s_atomic_sub"></a>

**s_atomic_sub**<br>
Subtract an unsigned 32-bit integer value stored in the data register from a value stored in a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_sub_x2"></a>

**s_atomic_sub_x2**<br>
Subtract an unsigned 64-bit integer value stored in the data register from a value stored in a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_swap"></a>

**s_atomic_swap**<br>
Swap an unsigned 32-bit integer value in the data register with a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_swap_x2"></a>

**s_atomic_swap_x2**<br>
Swap an unsigned 64-bit integer value in the data register with a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_umax"></a>

**s_atomic_umax**<br>
Select the maximum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in the scalar memory.  Update the scalar memory with the selected value.

<a id="amdgpu_synid_gfx950_op_s_atomic_umax_x2"></a>

**s_atomic_umax_x2**<br>
Select the maximum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in the scalar memory.  Update the scalar memory with the selected value.

<a id="amdgpu_synid_gfx950_op_s_atomic_umin"></a>

**s_atomic_umin**<br>
Select the minimum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in the scalar memory.  Update the scalar memory with the selected value.

<a id="amdgpu_synid_gfx950_op_s_atomic_umin_x2"></a>

**s_atomic_umin_x2**<br>
Select the minimum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in the scalar memory.  Update the scalar memory with the selected value.

<a id="amdgpu_synid_gfx950_op_s_atomic_xor"></a>

**s_atomic_xor**<br>
Calculate bitwise XOR given two unsigned 32-bit integer values stored in the data register and a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_atomic_xor_x2"></a>

**s_atomic_xor_x2**<br>
Calculate bitwise XOR given two unsigned 64-bit integer values stored in the data register and a location in the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_add"></a>

**s_buffer_atomic_add**<br>
Add two unsigned 32-bit integer values stored in the data register and a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_add_x2"></a>

**s_buffer_atomic_add_x2**<br>
Add two unsigned 64-bit integer values stored in the data register and a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_and"></a>

**s_buffer_atomic_and**<br>
Calculate bitwise AND given two unsigned 32-bit integer values stored in the data register and a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_and_x2"></a>

**s_buffer_atomic_and_x2**<br>
Calculate bitwise AND given two unsigned 64-bit integer values stored in the data register and a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_cmpswap"></a>

**s_buffer_atomic_cmpswap**<br>
Compare two unsigned 32-bit integer values stored in the data comparison register and a location in a scalar buffer surface.  Modify the memory location with a value in the data source register iff the comparison is equal.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_cmpswap_x2"></a>

**s_buffer_atomic_cmpswap_x2**<br>
Compare two unsigned 64-bit integer values stored in the data comparison register and a location in a scalar buffer surface.  Modify the memory location with a value in the data source register iff the comparison is equal.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_dec"></a>

**s_buffer_atomic_dec**<br>
Decrement an unsigned 32-bit integer value from a location in a scalar buffer surface with wraparound to a value in the data register if the decrement yields a negative value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_dec_x2"></a>

**s_buffer_atomic_dec_x2**<br>
Decrement an unsigned 64-bit integer value from a location in a scalar buffer surface with wraparound to a value in the data register if the decrement yields a negative value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_inc"></a>

**s_buffer_atomic_inc**<br>
Increment an unsigned 32-bit integer value from a location in a scalar buffer surface with wraparound to 0 if the value exceeds a value in the data register.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_inc_x2"></a>

**s_buffer_atomic_inc_x2**<br>
Increment an unsigned 64-bit integer value from a location in a scalar buffer surface with wraparound to 0 if the value exceeds a value in the data register.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_or"></a>

**s_buffer_atomic_or**<br>
Calculate bitwise OR given two unsigned 32-bit integer values stored in the data register and a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_or_x2"></a>

**s_buffer_atomic_or_x2**<br>
Calculate bitwise OR given two unsigned 64-bit integer values stored in the data register and a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_smax"></a>

**s_buffer_atomic_smax**<br>
Select the maximum of two signed 32-bit integer inputs, given two values stored in the data register and a location in a scalar buffer surface.  Update the scalar buffer with the selected value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_smax_x2"></a>

**s_buffer_atomic_smax_x2**<br>
Select the maximum of two signed 64-bit integer inputs, given two values stored in the data register and a location in a scalar buffer surface.  Update the scalar buffer with the selected value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_smin"></a>

**s_buffer_atomic_smin**<br>
Select the minimum of two signed 32-bit integer inputs, given two values stored in the data register and a location in a scalar buffer surface.  Update the scalar buffer with the selected value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_smin_x2"></a>

**s_buffer_atomic_smin_x2**<br>
Select the minimum of two signed 64-bit integer inputs, given two values stored in the data register and a location in a scalar buffer surface.  Update the scalar buffer with the selected value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_sub"></a>

**s_buffer_atomic_sub**<br>
Subtract an unsigned 32-bit integer value stored in the data register from a value stored in a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_sub_x2"></a>

**s_buffer_atomic_sub_x2**<br>
Subtract an unsigned 64-bit integer value stored in the data register from a value stored in a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_swap"></a>

**s_buffer_atomic_swap**<br>
Swap an unsigned 32-bit integer value in the data register with a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_swap_x2"></a>

**s_buffer_atomic_swap_x2**<br>
Swap an unsigned 64-bit integer value in the data register with a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_umax"></a>

**s_buffer_atomic_umax**<br>
Select the maximum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in a scalar buffer surface.  Update the scalar buffer with the selected value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_umax_x2"></a>

**s_buffer_atomic_umax_x2**<br>
Select the maximum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in a scalar buffer surface.  Update the scalar buffer with the selected value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_umin"></a>

**s_buffer_atomic_umin**<br>
Select the minimum of two unsigned 32-bit integer inputs, given two values stored in the data register and a location in a scalar buffer surface.  Update the scalar buffer with the selected value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_umin_x2"></a>

**s_buffer_atomic_umin_x2**<br>
Select the minimum of two unsigned 64-bit integer inputs, given two values stored in the data register and a location in a scalar buffer surface.  Update the scalar buffer with the selected value.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_xor"></a>

**s_buffer_atomic_xor**<br>
Calculate bitwise XOR given two unsigned 32-bit integer values stored in the data register and a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_atomic_xor_x2"></a>

**s_buffer_atomic_xor_x2**<br>
Calculate bitwise XOR given two unsigned 64-bit integer values stored in the data register and a location in a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_load_dword"></a>

**s_buffer_load_dword**<br>
Load 32 bits of data from a scalar buffer surface into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_buffer_load_dwordx16"></a>

**s_buffer_load_dwordx16**<br>
Load 512 bits of data from a scalar buffer surface into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_buffer_load_dwordx2"></a>

**s_buffer_load_dwordx2**<br>
Load 64 bits of data from a scalar buffer surface into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_buffer_load_dwordx4"></a>

**s_buffer_load_dwordx4**<br>
Load 128 bits of data from a scalar buffer surface into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_buffer_load_dwordx8"></a>

**s_buffer_load_dwordx8**<br>
Load 256 bits of data from a scalar buffer surface into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_buffer_store_dword"></a>

**s_buffer_store_dword**<br>
Store 32 bits of data from a scalar register into a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_store_dwordx2"></a>

**s_buffer_store_dwordx2**<br>
Store 64 bits of data from a scalar register into a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_buffer_store_dwordx4"></a>

**s_buffer_store_dwordx4**<br>
Store 128 bits of data from a scalar register into a scalar buffer surface.

<a id="amdgpu_synid_gfx950_op_s_dcache_discard"></a>

**s_dcache_discard**<br>
Discard one dirty scalar data L0 cache line.  A cache line is 64 bytes.  Typically, dirty cachelines (one which have been written by the shader) are written back to memory, but this instruction allows the shader to invalidate and not write back cachelines which it has previously written.  This is a performance optimization to be used when the shader knows it no longer needs that data.  Address is calculated the same as S_STORE_DWORD, except the 6 LSBs are ignored to get the 64 byte aligned address.  LGKM count is incremented by 1 for this opcode.

<a id="amdgpu_synid_gfx950_op_s_dcache_discard_x2"></a>

**s_dcache_discard_x2**<br>
Discard two consecutive dirty scalar data L0 cache lines.  A cache line is 64 bytes.  Typically, dirty cachelines (one which have been written by the shader) are written back to memory, but this instruction allows the shader to invalidate and not write back cachelines which it has previously written.  This is a performance optimization to be used when the shader knows it no longer needs that data.  Address is calculated the same as S_STORE_DWORD, except the 6 LSBs are ignored to get the 64 byte aligned address.  LGKM count is incremented by 2 for this opcode.

<a id="amdgpu_synid_gfx950_op_s_dcache_inv"></a>

**s_dcache_inv**<br>
Invalidate the scalar data L0 cache.

<a id="amdgpu_synid_gfx950_op_s_dcache_inv_vol"></a>

**s_dcache_inv_vol**<br>
Invalidate the scalar data L0 cache volatile lines.

<a id="amdgpu_synid_gfx950_op_s_dcache_wb"></a>

**s_dcache_wb**<br>
Write back dirty data in the scalar data L0 cache.

<a id="amdgpu_synid_gfx950_op_s_dcache_wb_vol"></a>

**s_dcache_wb_vol**<br>
Write back dirty data in the scalar data L0 cache volatile lines.

<a id="amdgpu_synid_gfx950_op_s_load_dword"></a>

**s_load_dword**<br>
Load 32 bits of data from the scalar memory into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_load_dwordx16"></a>

**s_load_dwordx16**<br>
Load 512 bits of data from the scalar memory into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_load_dwordx2"></a>

**s_load_dwordx2**<br>
Load 64 bits of data from the scalar memory into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_load_dwordx4"></a>

**s_load_dwordx4**<br>
Load 128 bits of data from the scalar memory into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_load_dwordx8"></a>

**s_load_dwordx8**<br>
Load 256 bits of data from the scalar memory into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_memrealtime"></a>

**s_memrealtime**<br>
Return current 64-bit RTC.

<a id="amdgpu_synid_gfx950_op_s_memtime"></a>

**s_memtime**<br>
Return current 64-bit timestamp.

<a id="amdgpu_synid_gfx950_op_s_scratch_load_dword"></a>

**s_scratch_load_dword**<br>
Load 32 bits of data from the scalar scratch aperture into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_scratch_load_dwordx2"></a>

**s_scratch_load_dwordx2**<br>
Load 64 bits of data from the scalar scratch aperture into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_scratch_load_dwordx4"></a>

**s_scratch_load_dwordx4**<br>
Load 128 bits of data from the scalar scratch aperture into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_scratch_store_dword"></a>

**s_scratch_store_dword**<br>
Store 32 bits of data from a scalar register into the scalar scratch aperture.

<a id="amdgpu_synid_gfx950_op_s_scratch_store_dwordx2"></a>

**s_scratch_store_dwordx2**<br>
Store 64 bits of data from a scalar register into the scalar scratch aperture.

<a id="amdgpu_synid_gfx950_op_s_scratch_store_dwordx4"></a>

**s_scratch_store_dwordx4**<br>
Store 128 bits of data from a scalar register into the scalar scratch aperture.

<a id="amdgpu_synid_gfx950_op_s_store_dword"></a>

**s_store_dword**<br>
Store 32 bits of data from a scalar register into the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_store_dwordx2"></a>

**s_store_dwordx2**<br>
Store 64 bits of data from a scalar register into the scalar memory.

<a id="amdgpu_synid_gfx950_op_s_store_dwordx4"></a>

**s_store_dwordx4**<br>
Store 128 bits of data from a scalar register into the scalar memory.

## SOP1

<a id="amdgpu_synid_gfx950_op_s_abs_i32"></a>

**s_abs_i32**<br>
Compute the absolute value of a scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_and_saveexec_b64"></a>

**s_and_saveexec_b64**<br>
Calculate bitwise AND on the scalar input and the EXEC mask, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.  The original EXEC mask is saved to the destination SGPRs before the bitwise operation is performed.

<a id="amdgpu_synid_gfx950_op_s_andn1_saveexec_b64"></a>

**s_andn1_saveexec_b64**<br>
Calculate bitwise AND on the EXEC mask and the negation of the scalar input, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.  The original EXEC mask is saved to the destination SGPRs before the bitwise operation is performed.

<a id="amdgpu_synid_gfx950_op_s_andn1_wrexec_b64"></a>

**s_andn1_wrexec_b64**<br>
Calculate bitwise AND on the EXEC mask and the negation of the scalar input, store the calculated result into the EXEC mask and also into the scalar destination register, and set SCC iff the calculated result is nonzero.  Unlike the SAVEEXEC series of opcodes, the value written to destination SGPRs is the result of the bitwise-op result.  EXEC and the destination SGPRs have the same value at the end of this instruction.  This instruction is intended to help accelerate waterfalling.

<a id="amdgpu_synid_gfx950_op_s_andn2_saveexec_b64"></a>

**s_andn2_saveexec_b64**<br>
Calculate bitwise AND on the scalar input and the negation of the EXEC mask, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.  The original EXEC mask is saved to the destination SGPRs before the bitwise operation is performed.

<a id="amdgpu_synid_gfx950_op_s_andn2_wrexec_b64"></a>

**s_andn2_wrexec_b64**<br>
Calculate bitwise AND on the scalar input and the negation of the EXEC mask, store the calculated result into the EXEC mask and also into the scalar destination register, and set SCC iff the calculated result is nonzero.  Unlike the SAVEEXEC series of opcodes, the value written to destination SGPRs is the result of the bitwise-op result.  EXEC and the destination SGPRs have the same value at the end of this instruction.  This instruction is intended to help accelerate waterfalling.

<a id="amdgpu_synid_gfx950_op_s_bcnt0_i32_b32"></a>

**s_bcnt0_i32_b32**<br>
Count the number of "0" bits in a scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_bcnt0_i32_b64"></a>

**s_bcnt0_i32_b64**<br>
Count the number of "0" bits in a scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_bcnt1_i32_b32"></a>

**s_bcnt1_i32_b32**<br>
Count the number of "1" bits in a scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_bcnt1_i32_b64"></a>

**s_bcnt1_i32_b64**<br>
Count the number of "1" bits in a scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_bitreplicate_b64_b32"></a>

**s_bitreplicate_b64_b32**<br>
Substitute each bit of a 32 bit scalar input with two instances of itself and store the result into a 64 bit scalar register.

<a id="amdgpu_synid_gfx950_op_s_bitset0_b32"></a>

**s_bitset0_b32**<br>
Given a bit offset in a scalar input, set the indicated bit in the destination scalar register to 0.

<a id="amdgpu_synid_gfx950_op_s_bitset0_b64"></a>

**s_bitset0_b64**<br>
Given a bit offset in a scalar input, set the indicated bit in the destination scalar register to 0.

<a id="amdgpu_synid_gfx950_op_s_bitset1_b32"></a>

**s_bitset1_b32**<br>
Given a bit offset in a scalar input, set the indicated bit in the destination scalar register to 1.

<a id="amdgpu_synid_gfx950_op_s_bitset1_b64"></a>

**s_bitset1_b64**<br>
Given a bit offset in a scalar input, set the indicated bit in the destination scalar register to 1.

<a id="amdgpu_synid_gfx950_op_s_brev_b32"></a>

**s_brev_b32**<br>
Reverse the order of bits in a scalar input and store the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_brev_b64"></a>

**s_brev_b64**<br>
Reverse the order of bits in a scalar input and store the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_cbranch_join"></a>

**s_cbranch_join**<br>
Conditional branch join point (end of conditional branch block).  S0 is saved CSP value.  See S_CBRANCH_G_FORK and S_CBRANCH_I_FORK for related instructions.

<a id="amdgpu_synid_gfx950_op_s_cmov_b32"></a>

**s_cmov_b32**<br>
Move scalar input into a scalar register iff SCC is nonzero.

<a id="amdgpu_synid_gfx950_op_s_cmov_b64"></a>

**s_cmov_b64**<br>
Move scalar input into a scalar register iff SCC is nonzero.

<a id="amdgpu_synid_gfx950_op_s_ff0_i32_b32"></a>

**s_ff0_i32_b32**<br>
Count the number of trailing "1" bits before the first "0" in a scalar input and store the result into a scalar register.  Store -1 if there are no "0" bits in the input.

<a id="amdgpu_synid_gfx950_op_s_ff0_i32_b64"></a>

**s_ff0_i32_b64**<br>
Count the number of trailing "1" bits before the first "0" in a scalar input and store the result into a scalar register.  Store -1 if there are no "0" bits in the input.

<a id="amdgpu_synid_gfx950_op_s_ff1_i32_b32"></a>

**s_ff1_i32_b32**<br>
Count the number of trailing "0" bits before the first "1" in a scalar input and store the result into a scalar register.  Store -1 if there are no "1" bits in the input.

<a id="amdgpu_synid_gfx950_op_s_ff1_i32_b64"></a>

**s_ff1_i32_b64**<br>
Count the number of trailing "0" bits before the first "1" in a scalar input and store the result into a scalar register.  Store -1 if there are no "1" bits in the input.

<a id="amdgpu_synid_gfx950_op_s_flbit_i32"></a>

**s_flbit_i32**<br>
Count the number of leading bits that are the same as the sign bit of a scalar input and store the result into a scalar register.  Store -1 if all input bits are the same.

<a id="amdgpu_synid_gfx950_op_s_flbit_i32_b32"></a>

**s_flbit_i32_b32**<br>
Count the number of leading "0" bits before the first "1" in a scalar input and store the result into a scalar register.  Store -1 if there are no "1" bits.

<a id="amdgpu_synid_gfx950_op_s_flbit_i32_b64"></a>

**s_flbit_i32_b64**<br>
Count the number of leading "0" bits before the first "1" in a scalar input and store the result into a scalar register.  Store -1 if there are no "1" bits.

<a id="amdgpu_synid_gfx950_op_s_flbit_i32_i64"></a>

**s_flbit_i32_i64**<br>
Count the number of leading bits that are the same as the sign bit of a scalar input and store the result into a scalar register.  Store -1 if all input bits are the same.

<a id="amdgpu_synid_gfx950_op_s_getpc_b64"></a>

**s_getpc_b64**<br>
Store the address of the next instruction to a scalar register.  The byte address of the instruction immediately <emph>following</> this instruction is saved to the destination.

<a id="amdgpu_synid_gfx950_op_s_mov_b32"></a>

**s_mov_b32**<br>
Move scalar input into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_mov_b64"></a>

**s_mov_b64**<br>
Move scalar input into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_movreld_b32"></a>

**s_movreld_b32**<br>
Move data from a scalar input into a relatively-indexed scalar register.

<a id="amdgpu_synid_gfx950_op_s_movreld_b64"></a>

**s_movreld_b64**<br>
Move data from a scalar input into a relatively-indexed scalar register.  The index in M0.u and the operand address in DST.u must be even for this operation.

<a id="amdgpu_synid_gfx950_op_s_movrels_b32"></a>

**s_movrels_b32**<br>
Move data from a relatively-indexed scalar register into another scalar register.

<a id="amdgpu_synid_gfx950_op_s_movrels_b64"></a>

**s_movrels_b64**<br>
Move data from a relatively-indexed scalar register into another scalar register.  The index in M0.u and the operand address in SRC0.u must be even for this operation.

<a id="amdgpu_synid_gfx950_op_s_nand_saveexec_b64"></a>

**s_nand_saveexec_b64**<br>
Calculate bitwise NAND on the scalar input and the EXEC mask, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.

<a id="amdgpu_synid_gfx950_op_s_nor_saveexec_b64"></a>

**s_nor_saveexec_b64**<br>
Calculate bitwise NOR on the scalar input and the EXEC mask, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.

<a id="amdgpu_synid_gfx950_op_s_not_b32"></a>

**s_not_b32**<br>
Calculate bitwise negation on a scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_not_b64"></a>

**s_not_b64**<br>
Calculate bitwise negation on a scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_or_saveexec_b64"></a>

**s_or_saveexec_b64**<br>
Calculate bitwise OR on the scalar input and the EXEC mask, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.  The original EXEC mask is saved to the destination SGPRs before the bitwise operation is performed.

<a id="amdgpu_synid_gfx950_op_s_orn1_saveexec_b64"></a>

**s_orn1_saveexec_b64**<br>
Calculate bitwise OR on the EXEC mask and the negation of the scalar input, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.  The original EXEC mask is saved to the destination SGPRs before the bitwise operation is performed.

<a id="amdgpu_synid_gfx950_op_s_orn2_saveexec_b64"></a>

**s_orn2_saveexec_b64**<br>
Calculate bitwise OR on the scalar input and the negation of the EXEC mask, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.  The original EXEC mask is saved to the destination SGPRs before the bitwise operation is performed.

<a id="amdgpu_synid_gfx950_op_s_quadmask_b32"></a>

**s_quadmask_b32**<br>
Reduce a pixel mask from the scalar input into a quad mask, store the result in a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_quadmask_b64"></a>

**s_quadmask_b64**<br>
Reduce a pixel mask from the scalar input into a quad mask, store the result in a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_rfe_b64"></a>

**s_rfe_b64**<br>
Return from the exception handler.  Clear the wave's PRIV bit and then jump to an address specified by the scalar input.  The argument is a byte address of the instruction to jump to; this address is likely derived from the state passed into the trap handler.  This instruction may only be used within a trap handler.

<a id="amdgpu_synid_gfx950_op_s_set_gpr_idx_idx"></a>

**s_set_gpr_idx_idx**<br>
Set the index used in vector GPR indexing.  S_SET_GPR_IDX_ON, S_SET_GPR_IDX_OFF, S_SET_GPR_IDX_MODE and S_SET_GPR_IDX_IDX are related instructions.

<a id="amdgpu_synid_gfx950_op_s_setpc_b64"></a>

**s_setpc_b64**<br>
Jump to an address specified in a scalar register.  The argument is a byte address of the instruction to jump to.

<a id="amdgpu_synid_gfx950_op_s_sext_i32_i16"></a>

**s_sext_i32_i16**<br>
Sign extend a signed 16 bit scalar input to 32 bits and store the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_sext_i32_i8"></a>

**s_sext_i32_i8**<br>
Sign extend a signed 8 bit scalar input to 32 bits and store the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_swappc_b64"></a>

**s_swappc_b64**<br>
Store the address of the next instruction to a scalar register and then jump to an address specified in the scalar input.  The argument is a byte address of the instruction to jump to.  The byte address of the instruction immediately <emph>following</> this instruction is saved to the destination.

<a id="amdgpu_synid_gfx950_op_s_wqm_b32"></a>

**s_wqm_b32**<br>
Given an active pixel mask in a scalar input, calculate whole quad mode mask for that input, store the result into a scalar register and set SCC iff the result is nonzero.  In whole quad mode, if any pixel in a quad is active then all pixels of the quad are marked active.

<a id="amdgpu_synid_gfx950_op_s_wqm_b64"></a>

**s_wqm_b64**<br>
Given an active pixel mask in a scalar input, calculate whole quad mode mask for that input, store the result into a scalar register and set SCC iff the result is nonzero.  In whole quad mode, if any pixel in a quad is active then all pixels of the quad are marked active.

<a id="amdgpu_synid_gfx950_op_s_xnor_saveexec_b64"></a>

**s_xnor_saveexec_b64**<br>
Calculate bitwise XNOR on the scalar input and the EXEC mask, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.

<a id="amdgpu_synid_gfx950_op_s_xor_saveexec_b64"></a>

**s_xor_saveexec_b64**<br>
Calculate bitwise XOR on the scalar input and the EXEC mask, store the calculated result into the EXEC mask, set SCC iff the calculated result is nonzero and store the <i>original</i> value of the EXEC mask into the scalar destination register.  The original EXEC mask is saved to the destination SGPRs before the bitwise operation is performed.

## SOP2

<a id="amdgpu_synid_gfx950_op_s_absdiff_i32"></a>

**s_absdiff_i32**<br>
Calculate the absolute value of difference between two scalar inputs, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_add_i32"></a>

**s_add_i32**<br>
Add two signed 32-bit integer inputs, store the result into a scalar register and store the carry-out bit into SCC.

<a id="amdgpu_synid_gfx950_op_s_add_u32"></a>

**s_add_u32**<br>
Add two unsigned 32-bit integer inputs, store the result into a scalar register and store the carry-out bit into SCC.

<a id="amdgpu_synid_gfx950_op_s_addc_u32"></a>

**s_addc_u32**<br>
Add two unsigned 32-bit integer inputs and a carry-in bit from SCC, store the result into a scalar register and store the carry-out bit into SCC.

<a id="amdgpu_synid_gfx950_op_s_and_b32"></a>

**s_and_b32**<br>
Calculate bitwise AND on two scalar inputs, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_and_b64"></a>

**s_and_b64**<br>
Calculate bitwise AND on two scalar inputs, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_andn2_b32"></a>

**s_andn2_b32**<br>
Calculate bitwise AND with the first input and the negation of the second input, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_andn2_b64"></a>

**s_andn2_b64**<br>
Calculate bitwise AND with the first input and the negation of the second input, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_ashr_i32"></a>

**s_ashr_i32**<br>
Given a shift count in the second scalar input, calculate the arithmetic shift right (preserving sign bit) of the first scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_ashr_i64"></a>

**s_ashr_i64**<br>
Given a shift count in the second scalar input, calculate the arithmetic shift right (preserving sign bit) of the first scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_bfe_i32"></a>

**s_bfe_i32**<br>
Extract a signed bitfield from the first input using field offset and size encoded in the second input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_bfe_i64"></a>

**s_bfe_i64**<br>
Extract a signed bitfield from the first input using field offset and size encoded in the second input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_bfe_u32"></a>

**s_bfe_u32**<br>
Extract an unsigned bitfield from the first input using field offset and size encoded in the second input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_bfe_u64"></a>

**s_bfe_u64**<br>
Extract an unsigned bitfield from the first input using field offset and size encoded in the second input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_bfm_b32"></a>

**s_bfm_b32**<br>
Calculate a bitfield mask given a field offset and size and store the result in a scalar register.

<a id="amdgpu_synid_gfx950_op_s_bfm_b64"></a>

**s_bfm_b64**<br>
Calculate a bitfield mask given a field offset and size and store the result in a scalar register.

<a id="amdgpu_synid_gfx950_op_s_cbranch_g_fork"></a>

**s_cbranch_g_fork**<br>
Conditional branch using branch-stack.  S0 = compare mask (VCC or any SGPR) and S1 = 64-bit byte address of target instruction.  See also S_CBRANCH_JOIN.

<a id="amdgpu_synid_gfx950_op_s_cselect_b32"></a>

**s_cselect_b32**<br>
Select the first input if SCC is true otherwise select the second input, then store the selected input into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_cselect_b64"></a>

**s_cselect_b64**<br>
Select the first input if SCC is true otherwise select the second input, then store the selected input into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_lshl1_add_u32"></a>

**s_lshl1_add_u32**<br>
Calculate the logical shift left of the first input by 1, then add the second input, store the result into a scalar register and set SCC iff the summation results in an unsigned overflow.

<a id="amdgpu_synid_gfx950_op_s_lshl2_add_u32"></a>

**s_lshl2_add_u32**<br>
Calculate the logical shift left of the first input by 2, then add the second input, store the result into a scalar register and set SCC iff the summation results in an unsigned overflow.

<a id="amdgpu_synid_gfx950_op_s_lshl3_add_u32"></a>

**s_lshl3_add_u32**<br>
Calculate the logical shift left of the first input by 3, then add the second input, store the result into a scalar register and set SCC iff the summation results in an unsigned overflow.

<a id="amdgpu_synid_gfx950_op_s_lshl4_add_u32"></a>

**s_lshl4_add_u32**<br>
Calculate the logical shift left of the first input by 4, then add the second input, store the result into a scalar register and set SCC iff the summation results in an unsigned overflow.

<a id="amdgpu_synid_gfx950_op_s_lshl_b32"></a>

**s_lshl_b32**<br>
Given a shift count in the second scalar input, calculate the logical shift left of the first scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_lshl_b64"></a>

**s_lshl_b64**<br>
Given a shift count in the second scalar input, calculate the logical shift left of the first scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_lshr_b32"></a>

**s_lshr_b32**<br>
Given a shift count in the second scalar input, calculate the logical shift right of the first scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_lshr_b64"></a>

**s_lshr_b64**<br>
Given a shift count in the second scalar input, calculate the logical shift right of the first scalar input, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_max_i32"></a>

**s_max_i32**<br>
Select the maximum of two signed 32-bit integer inputs, store the selected value into a scalar register and set SCC iff the first value is selected.

<a id="amdgpu_synid_gfx950_op_s_max_u32"></a>

**s_max_u32**<br>
Select the maximum of two unsigned 32-bit integer inputs, store the selected value into a scalar register and set SCC iff the first value is selected.

<a id="amdgpu_synid_gfx950_op_s_min_i32"></a>

**s_min_i32**<br>
Select the minimum of two signed 32-bit integer inputs, store the selected value into a scalar register and set SCC iff the first value is selected.

<a id="amdgpu_synid_gfx950_op_s_min_u32"></a>

**s_min_u32**<br>
Select the minimum of two unsigned 32-bit integer inputs, store the selected value into a scalar register and set SCC iff the first value is selected.

<a id="amdgpu_synid_gfx950_op_s_mul_hi_i32"></a>

**s_mul_hi_i32**<br>
Multiply two signed integers and store the high 32 bits of the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_mul_hi_u32"></a>

**s_mul_hi_u32**<br>
Multiply two unsigned integers and store the high 32 bits of the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_mul_i32"></a>

**s_mul_i32**<br>
Multiply two signed 32-bit integer inputs and store the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_nand_b32"></a>

**s_nand_b32**<br>
Calculate bitwise NAND on two scalar inputs, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_nand_b64"></a>

**s_nand_b64**<br>
Calculate bitwise NAND on two scalar inputs, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_nor_b32"></a>

**s_nor_b32**<br>
Calculate bitwise NOR on two scalar inputs, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_nor_b64"></a>

**s_nor_b64**<br>
Calculate bitwise NOR on two scalar inputs, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_or_b32"></a>

**s_or_b32**<br>
Calculate bitwise OR on two scalar inputs, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_or_b64"></a>

**s_or_b64**<br>
Calculate bitwise OR on two scalar inputs, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_orn2_b32"></a>

**s_orn2_b32**<br>
Calculate bitwise OR with the first input and the negation of the second input, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_orn2_b64"></a>

**s_orn2_b64**<br>
Calculate bitwise OR with the first input and the negation of the second input, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_pack_hh_b32_b16"></a>

**s_pack_hh_b32_b16**<br>
Pack two 16-bit scalar values into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_pack_lh_b32_b16"></a>

**s_pack_lh_b32_b16**<br>
Pack two 16-bit scalar values into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_pack_ll_b32_b16"></a>

**s_pack_ll_b32_b16**<br>
Pack two 16-bit scalar values into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_rfe_restore_b64"></a>

**s_rfe_restore_b64**<br>
Return from exception handler and continue.  This instruction may only be used within a trap handler.

<a id="amdgpu_synid_gfx950_op_s_sub_i32"></a>

**s_sub_i32**<br>
Subtract the second signed 32-bit integer input from the first input, store the result into a scalar register and store the carry-out bit into SCC.

<a id="amdgpu_synid_gfx950_op_s_sub_u32"></a>

**s_sub_u32**<br>
Subtract the second unsigned 32-bit integer input from the first input, store the result into a scalar register and store the carry-out bit into SCC.

<a id="amdgpu_synid_gfx950_op_s_subb_u32"></a>

**s_subb_u32**<br>
Subtract the second unsigned 32-bit integer input from the first input, subtract the carry-in bit, store the result into a scalar register and store the carry-out bit into SCC.

<a id="amdgpu_synid_gfx950_op_s_xnor_b32"></a>

**s_xnor_b32**<br>
Calculate bitwise XNOR on two scalar inputs, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_xnor_b64"></a>

**s_xnor_b64**<br>
Calculate bitwise XNOR on two scalar inputs, store the result into a scalar register and set SCC if the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_xor_b32"></a>

**s_xor_b32**<br>
Calculate bitwise XOR on two scalar inputs, store the result into a scalar register and set SCC iff the result is nonzero.

<a id="amdgpu_synid_gfx950_op_s_xor_b64"></a>

**s_xor_b64**<br>
Calculate bitwise XOR on two scalar inputs, store the result into a scalar register and set SCC iff the result is nonzero.

## SOPC

<a id="amdgpu_synid_gfx950_op_s_bitcmp0_b32"></a>

**s_bitcmp0_b32**<br>
Extract a bit from the first scalar input based on an index in the second scalar input, and set SCC to 1 iff the extracted bit is equal to 0.

<a id="amdgpu_synid_gfx950_op_s_bitcmp0_b64"></a>

**s_bitcmp0_b64**<br>
Extract a bit from the first scalar input based on an index in the second scalar input, and set SCC to 1 iff the extracted bit is equal to 0.

<a id="amdgpu_synid_gfx950_op_s_bitcmp1_b32"></a>

**s_bitcmp1_b32**<br>
Extract a bit from the first scalar input based on an index in the second scalar input, and set SCC to 1 iff the extracted bit is equal to 1.

<a id="amdgpu_synid_gfx950_op_s_bitcmp1_b64"></a>

**s_bitcmp1_b64**<br>
Extract a bit from the first scalar input based on an index in the second scalar input, and set SCC to 1 iff the extracted bit is equal to 1.

<a id="amdgpu_synid_gfx950_op_s_cmp_eq_i32"></a>

**s_cmp_eq_i32**<br>
Set SCC to 1 iff the first scalar input is equal to the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_eq_u32"></a>

**s_cmp_eq_u32**<br>
Set SCC to 1 iff the first scalar input is equal to the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_eq_u64"></a>

**s_cmp_eq_u64**<br>
Set SCC to 1 iff the first scalar input is equal to the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_ge_i32"></a>

**s_cmp_ge_i32**<br>
Set SCC to 1 iff the first scalar input is greater than or equal to the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_ge_u32"></a>

**s_cmp_ge_u32**<br>
Set SCC to 1 iff the first scalar input is greater than or equal to the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_gt_i32"></a>

**s_cmp_gt_i32**<br>
Set SCC to 1 iff the first scalar input is greater than the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_gt_u32"></a>

**s_cmp_gt_u32**<br>
Set SCC to 1 iff the first scalar input is greater than the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_le_i32"></a>

**s_cmp_le_i32**<br>
Set SCC to 1 iff the first scalar input is less than or equal to the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_le_u32"></a>

**s_cmp_le_u32**<br>
Set SCC to 1 iff the first scalar input is less than or equal to the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_lg_i32"></a>

**s_cmp_lg_i32**<br>
Set SCC to 1 iff the first scalar input is less than or greater than the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_lg_u32"></a>

**s_cmp_lg_u32**<br>
Set SCC to 1 iff the first scalar input is less than or greater than the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_lg_u64"></a>

**s_cmp_lg_u64**<br>
Set SCC to 1 iff the first scalar input is less than or greater than the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_lt_i32"></a>

**s_cmp_lt_i32**<br>
Set SCC to 1 iff the first scalar input is less than the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_cmp_lt_u32"></a>

**s_cmp_lt_u32**<br>
Set SCC to 1 iff the first scalar input is less than the second scalar input.

<a id="amdgpu_synid_gfx950_op_s_set_gpr_idx_on"></a>

**s_set_gpr_idx_on**<br>
Enable GPR indexing mode.  Vector operations after this perform relative GPR addressing based on the contents of M0.  The index is specified in the SRC0 operand.  The raw bits of the SRC1 field are read and used to set the enable bits.  S1[0] = VSRC0_REL, S1[1] = VSRC1_REL, S1[2] = VSRC2_REL and S1[3] = VDST_REL.  S_SET_GPR_IDX_ON, S_SET_GPR_IDX_OFF, S_SET_GPR_IDX_MODE and S_SET_GPR_IDX_IDX are related instructions.

<a id="amdgpu_synid_gfx950_op_s_setvskip"></a>

**s_setvskip**<br>
Enables or disables VSKIP mode.  When VSKIP is enabled, no VOP*/M*BUF/MIMG/DS/FLAT instructions are issued.  Note that VSKIPped memory instructions do not manipulate the waitcnt counters; as a result, if there are outstanding memory requests the shader may want to issue S_WAITCNT 0 prior to enabling VSKIP, otherwise the shader must be careful not to count VSKIPped instructions in waitcnt calculations.

## SOPK

<a id="amdgpu_synid_gfx950_op_s_addk_i32"></a>

**s_addk_i32**<br>
Add a scalar input and the sign extension of a literal 16-bit constant, store the result into a scalar register and store the carry-out bit into SCC.

<a id="amdgpu_synid_gfx950_op_s_call_b64"></a>

**s_call_b64**<br>
Store the address of the next instruction to a scalar register and then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.  The byte address of the instruction immediately <emph>following</> this instruction is saved to the destination.

<a id="amdgpu_synid_gfx950_op_s_cbranch_i_fork"></a>

**s_cbranch_i_fork**<br>
Conditional branch using branch-stack.  S0 = compare mask (VCC or any SGPR), and SIMM16 = signed DWORD branch offset relative to next instruction.  See also S_CBRANCH_JOIN.

<a id="amdgpu_synid_gfx950_op_s_cmovk_i32"></a>

**s_cmovk_i32**<br>
Move the sign extension of a literal 16-bit constant into a scalar register iff SCC is nonzero.

<a id="amdgpu_synid_gfx950_op_s_cmpk_eq_i32"></a>

**s_cmpk_eq_i32**<br>
Set SCC to 1 iff scalar input is equal to the sign extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_eq_u32"></a>

**s_cmpk_eq_u32**<br>
Set SCC to 1 iff scalar input is equal to the zero extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_ge_i32"></a>

**s_cmpk_ge_i32**<br>
Set SCC to 1 iff scalar input is greater than or equal to the sign extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_ge_u32"></a>

**s_cmpk_ge_u32**<br>
Set SCC to 1 iff scalar input is greater than or equal to the zero extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_gt_i32"></a>

**s_cmpk_gt_i32**<br>
Set SCC to 1 iff scalar input is greater than the sign extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_gt_u32"></a>

**s_cmpk_gt_u32**<br>
Set SCC to 1 iff scalar input is greater than the zero extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_le_i32"></a>

**s_cmpk_le_i32**<br>
Set SCC to 1 iff scalar input is less than or equal to the sign extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_le_u32"></a>

**s_cmpk_le_u32**<br>
Set SCC to 1 iff scalar input is less than or equal to the zero extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_lg_i32"></a>

**s_cmpk_lg_i32**<br>
Set SCC to 1 iff scalar input is less than or greater than the sign extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_lg_u32"></a>

**s_cmpk_lg_u32**<br>
Set SCC to 1 iff scalar input is less than or greater than the zero extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_lt_i32"></a>

**s_cmpk_lt_i32**<br>
Set SCC to 1 iff scalar input is less than the sign extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_cmpk_lt_u32"></a>

**s_cmpk_lt_u32**<br>
Set SCC to 1 iff scalar input is less than the zero extension of a literal 16-bit constant.

<a id="amdgpu_synid_gfx950_op_s_getreg_b32"></a>

**s_getreg_b32**<br>
Read some or all of a hardware register into the LSBs of destination.

<a id="amdgpu_synid_gfx950_op_s_movk_i32"></a>

**s_movk_i32**<br>
Sign extend a literal 16-bit constant and store the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_mulk_i32"></a>

**s_mulk_i32**<br>
Multiply a scalar input with the sign extension of a literal 16-bit constant and store the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_s_setreg_b32"></a>

**s_setreg_b32**<br>
Write some or all of the LSBs of source argument into a hardware register.

<a id="amdgpu_synid_gfx950_op_s_setreg_imm32_b32"></a>

**s_setreg_imm32_b32**<br>
Write some or all of the LSBs of a 32-bit literal constant into a hardware register; this instruction requires a 32-bit literal constant.

## SOPP

<a id="amdgpu_synid_gfx950_op_s_barrier"></a>

**s_barrier**<br>
Synchronize waves within a threadgroup.  If not all waves of the threadgroup have been created yet, waits for entire group before proceeding.  If some waves in the threadgroup have already terminated, this waits on only the surviving waves.  Barriers are legal inside trap handlers.  Barrier instructions do not wait for any counters to go to zero before issuing.  If the barrier is being used to protect an outstanding memory operation use the appropriate S_WAITCNT instruction before the barrier.

<a id="amdgpu_synid_gfx950_op_s_branch"></a>

**s_branch**<br>
Jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_cdbgsys"></a>

**s_cbranch_cdbgsys**<br>
If the system debug flag is set then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_cdbgsys_and_user"></a>

**s_cbranch_cdbgsys_and_user**<br>
If the system and user debug flag are set then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_cdbgsys_or_user"></a>

**s_cbranch_cdbgsys_or_user**<br>
If the system or user debug flag is set then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_cdbguser"></a>

**s_cbranch_cdbguser**<br>
If the user debug flag is set then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_execnz"></a>

**s_cbranch_execnz**<br>
If EXECZ is 0 then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_execz"></a>

**s_cbranch_execz**<br>
If EXECZ is 1 then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_scc0"></a>

**s_cbranch_scc0**<br>
If SCC is 0 then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_scc1"></a>

**s_cbranch_scc1**<br>
If SCC is 1 then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_vccnz"></a>

**s_cbranch_vccnz**<br>
If VCCZ is 0 then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_cbranch_vccz"></a>

**s_cbranch_vccz**<br>
If VCCZ is 1 then jump to a constant offset relative to the current PC.  The literal argument is a signed DWORD offset relative to the PC of the next instruction.

<a id="amdgpu_synid_gfx950_op_s_decperflevel"></a>

**s_decperflevel**<br>
Decrement performance counter specified in SIMM16[3:0] by 1.

<a id="amdgpu_synid_gfx950_op_s_endpgm"></a>

**s_endpgm**<br>
End of program;   terminate wavefront.  The hardware implicitly executes <opcode>S_WAITCNT</> 0 before executing this instruction. See <opcode>S_ENDPGM_SAVED</> for the context-switch version of this instruction. @if{SHOW_GRAPHICS} See <opcode>S_ENDPGM_ORDERED_PS_DONE</> for the POPS critical region version of this instruction.@endif

<a id="amdgpu_synid_gfx950_op_s_endpgm_ordered_ps_done"></a>

**s_endpgm_ordered_ps_done**<br>
End of program;  signal that a wave has exited its POPS critical section and terminate wavefront.  The hardware implicitly executes <opcode>S_WAITCNT</> 0 before executing this instruction. This instruction is an optimization that combines <opcode>S_SENDMSG</> MSG_ORDERED_PS_DONE and <opcode>S_ENDPGM</>; there may be cases where the message needs to be sent separately, in which case the shader can be terminated with a normal S_ENDPGM instruction. See <opcode>S_ENDPGM</> for additional variants.

<a id="amdgpu_synid_gfx950_op_s_endpgm_saved"></a>

**s_endpgm_saved**<br>
End of program; signal that a wave has been saved by the context-switch trap handler and  terminate wavefront.  The hardware implicitly executes <opcode>S_WAITCNT</> 0 before executing this instruction. See <opcode>S_ENDPGM</> for additional variants.

<a id="amdgpu_synid_gfx950_op_s_icache_inv"></a>

**s_icache_inv**<br>
Invalidate entire first level instruction cache.  There must be 16 separate S_NOP instructions or a jump/branch instruction after this instruction to ensure the internal instruction buffers are also invalidated.  @if{SHOW_AMDONLY} The number of S_NOPs required depends on the size of the shader instruction buffer, which in current generations is 16 DWORDs long.  Older architectures had a 12 DWORD instruction buffer and in those architectures, 12 S_NOP instructions were sufficient. @endif

<a id="amdgpu_synid_gfx950_op_s_incperflevel"></a>

**s_incperflevel**<br>
Increment performance counter specified in SIMM16[3:0] by 1.

<a id="amdgpu_synid_gfx950_op_s_nop"></a>

**s_nop**<br>
Do nothing.  Delay issue of next instruction by a small, fixed amount.  Insert 0..15 wait states based on SIMM16[3:0].  0x0 means the next instruction can issue on the next clock, 0xf means the next instruction can issue 16 clocks later.

<a id="amdgpu_synid_gfx950_op_s_sendmsg"></a>

**s_sendmsg**<br>
Send a message upstream to graphics control hardware .  SIMM16[9:0] contains the message type.

<a id="amdgpu_synid_gfx950_op_s_sendmsghalt"></a>

**s_sendmsghalt**<br>
Send a message upstream to graphics control hardware and then HALT the wavefront.  SIMM16[9:0] contains the message type.

<a id="amdgpu_synid_gfx950_op_s_set_gpr_idx_mode"></a>

**s_set_gpr_idx_mode**<br>
Modify the mode used for vector GPR indexing.\fThe raw contents of the source field are read and used to set the enable bits. SIMM16[0] = VSRC0_REL, SIMM16[1] = VSRC1_REL, SIMM16[2] = VSRC2_REL and SIMM16[3] = VDST_REL.\fS_SET_GPR_IDX_ON, S_SET_GPR_IDX_OFF, S_SET_GPR_IDX_MODE and S_SET_GPR_IDX_IDX are related instructions.

<a id="amdgpu_synid_gfx950_op_s_set_gpr_idx_off"></a>

**s_set_gpr_idx_off**<br>
Clear GPR indexing mode.  Vector operations after this do not perform relative GPR addressing regardless of the contents of M0.  This instruction does not modify M0.\fS_SET_GPR_IDX_ON, S_SET_GPR_IDX_OFF, S_SET_GPR_IDX_MODE and S_SET_GPR_IDX_IDX are related instructions.

<a id="amdgpu_synid_gfx950_op_s_set_valu_coexec_mode"></a>

**s_set_valu_coexec_mode**<br>
Set the vector ALU co-execution mode to the value encoded in SIMM16[1:0] for the next VALU instruction.  The co-execution mode is cleared to zero after the next VALU instruction is issued.  SIMM16[0]: Execute next VALU instruction in isolation, Compares to global config SQ_CONFIG1.DISABLE_VALU_COEXEC.  SIMM16[1]: Allocate 1 additional VGPR to both even/odd VGPR reservation for next VALU instruction, Compares to global config bit SQ_CONFIG1.VGPR_ARB_PLUS1.

<a id="amdgpu_synid_gfx950_op_s_sethalt"></a>

**s_sethalt**<br>
Set or clear the HALT status bit.  Set HALT bit to value of SIMM16[0]; 1 = halt, 0 = clear HALT bit.  The halt flag is ignored while PRIV == 1 (inside trap handlers) but the shader halts after the handler returns if HALT is still set at that time.

<a id="amdgpu_synid_gfx950_op_s_setkill"></a>

**s_setkill**<br>
Kill this wave if the least significant bit of the immediate constant is 1.  Used primarily for debugging kill wave host command behavior.

<a id="amdgpu_synid_gfx950_op_s_setprio"></a>

**s_setprio**<br>
Change wave user priority.  User settable wave priority is set to SIMM16[1:0].  0 is the lowest priority and 3 is the highest.  The overall wave priority is {SPIPrio[1:0], UserPrio[1:0], WaveAge[3:0]}.  @if{SHOW_AMDONLY} Note that non-MI programs compute a different wave priority base on the sum of SysPrio and UserPrio. @endif

<a id="amdgpu_synid_gfx950_op_s_sleep"></a>

**s_sleep**<br>
Cause a wave to sleep for up to ~8000 clocks.  The wave sleeps for (64*(SIMM16[6:0]-1) ..  64*SIMM16[6:0]) clocks.  The exact amount of delay is approximate.  Compare with S_NOP.  When SIMM16[6:0] is zero then no sleep occurs.

<a id="amdgpu_synid_gfx950_op_s_trap"></a>

**s_trap**<br>
Enter the trap handler.  This instruction may be generated internally as well in response to a host trap (HT = 1) or an exception.  TrapID 0 is reserved for hardware use and should not be used in a shader-generated trap.

<a id="amdgpu_synid_gfx950_op_s_ttracedata"></a>

**s_ttracedata**<br>
Send M0 as user data to the thread trace stream.

<a id="amdgpu_synid_gfx950_op_s_waitcnt"></a>

**s_waitcnt**<br>
Wait for the counts of outstanding local data share, vector memory and export instructions to be at or below the specified levels.  @code SIMM16[3:0] = vmcount (vector memory operations) lower bits [3:0],\fSIMM16[6:4] = export/mem-write-data count,\fSIMM16[11:8] = LGKMcnt (scalar-mem/GDS/LDS count),\fSIMM16[15:14] = vmcount (vector memory operations) upper bits [5:4].\f@text

<a id="amdgpu_synid_gfx950_op_s_wakeup"></a>

**s_wakeup**<br>
Allow a wave to 'ping' all the other waves in its threadgroup to force them to wake up early from an <opcode>S_SLEEP</> instruction.  The ping is ignored if the waves are not sleeping.  This allows for efficient polling on a memory location.  The waves which are polling can sit in a long S_SLEEP between memory reads, but the wave which writes the value can tell them all to wake up early now that the data is available.  This method is also safe from races since any waves that miss the ping resume when they complete their S_SLEEP.  If the wave executing S_WAKEUP is in a threadgroup (in_tg set), then it wakes up all waves associated with the same threadgroup ID.  Otherwise, S_WAKEUP is treated as an <opcode>S_NOP</>.

## VOP1

<a id="amdgpu_synid_gfx950_op_v_accvgpr_mov_b32"></a>

**v_accvgpr_mov_b32**<br>
Move data from one accumulator register to another accumulator register.

<a id="amdgpu_synid_gfx950_op_v_accvgpr_mov_b32_dpp"></a>

**v_accvgpr_mov_b32_dpp**<br>
See v_accvgpr_mov_b32.

<a id="amdgpu_synid_gfx950_op_v_accvgpr_mov_b32_sdwa"></a>

**v_accvgpr_mov_b32_sdwa**<br>
See v_accvgpr_mov_b32.

<a id="amdgpu_synid_gfx950_op_v_bfrev_b32"></a>

**v_bfrev_b32**<br>
Reverse the order of bits in a vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_bfrev_b32_dpp"></a>

**v_bfrev_b32_dpp**<br>
See v_bfrev_b32.

<a id="amdgpu_synid_gfx950_op_v_bfrev_b32_sdwa"></a>

**v_bfrev_b32_sdwa**<br>
See v_bfrev_b32.

<a id="amdgpu_synid_gfx950_op_v_ceil_f16"></a>

**v_ceil_f16**<br>
Round the half-precision float input up to next integer and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ceil_f16_dpp"></a>

**v_ceil_f16_dpp**<br>
See v_ceil_f16.

<a id="amdgpu_synid_gfx950_op_v_ceil_f16_sdwa"></a>

**v_ceil_f16_sdwa**<br>
See v_ceil_f16.

<a id="amdgpu_synid_gfx950_op_v_ceil_f32"></a>

**v_ceil_f32**<br>
Round the single-precision float input up to next integer and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ceil_f32_dpp"></a>

**v_ceil_f32_dpp**<br>
See v_ceil_f32.

<a id="amdgpu_synid_gfx950_op_v_ceil_f32_sdwa"></a>

**v_ceil_f32_sdwa**<br>
See v_ceil_f32.

<a id="amdgpu_synid_gfx950_op_v_ceil_f64"></a>

**v_ceil_f64**<br>
Round the double-precision float input up to next integer and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ceil_f64_dpp"></a>

**v_ceil_f64_dpp**<br>
See v_ceil_f64.

<a id="amdgpu_synid_gfx950_op_v_clrexcp"></a>

**v_clrexcp**<br>
Clear this wave's exception state in the vector ALU.

<a id="amdgpu_synid_gfx950_op_v_cos_f16"></a>

**v_cos_f16**<br>
Calculate the trigonometric cosine of a half-precision float value using IEEE rules and store the result into a vector register.  The operand is calculated by scaling the vector input by 2 PI.

<a id="amdgpu_synid_gfx950_op_v_cos_f16_dpp"></a>

**v_cos_f16_dpp**<br>
See v_cos_f16.

<a id="amdgpu_synid_gfx950_op_v_cos_f16_sdwa"></a>

**v_cos_f16_sdwa**<br>
See v_cos_f16.

<a id="amdgpu_synid_gfx950_op_v_cos_f32"></a>

**v_cos_f32**<br>
Calculate the trigonometric cosine of a single-precision float value using IEEE rules and store the result into a vector register.  The operand is calculated by scaling the vector input by 2 PI.

<a id="amdgpu_synid_gfx950_op_v_cos_f32_dpp"></a>

**v_cos_f32_dpp**<br>
See v_cos_f32.

<a id="amdgpu_synid_gfx950_op_v_cos_f32_sdwa"></a>

**v_cos_f32_sdwa**<br>
See v_cos_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_f16_f32"></a>

**v_cvt_f16_f32**<br>
Convert from a single-precision float input to a half-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f16_f32_dpp"></a>

**v_cvt_f16_f32_dpp**<br>
See v_cvt_f16_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_f16_f32_sdwa"></a>

**v_cvt_f16_f32_sdwa**<br>
See v_cvt_f16_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_f16_i16"></a>

**v_cvt_f16_i16**<br>
Convert from a signed 16-bit integer input to a half-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f16_i16_dpp"></a>

**v_cvt_f16_i16_dpp**<br>
See v_cvt_f16_i16.

<a id="amdgpu_synid_gfx950_op_v_cvt_f16_i16_sdwa"></a>

**v_cvt_f16_i16_sdwa**<br>
See v_cvt_f16_i16.

<a id="amdgpu_synid_gfx950_op_v_cvt_f16_u16"></a>

**v_cvt_f16_u16**<br>
Convert from an unsigned 16-bit integer input to a half-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f16_u16_dpp"></a>

**v_cvt_f16_u16_dpp**<br>
See v_cvt_f16_u16.

<a id="amdgpu_synid_gfx950_op_v_cvt_f16_u16_sdwa"></a>

**v_cvt_f16_u16_sdwa**<br>
See v_cvt_f16_u16.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_bf16"></a>

**v_cvt_f32_bf16**<br>
Convert from a BF16 float input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_bf16_dpp"></a>

**v_cvt_f32_bf16_dpp**<br>
See v_cvt_f32_bf16.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_bf16_sdwa"></a>

**v_cvt_f32_bf16_sdwa**<br>
See v_cvt_f32_bf16.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_bf8"></a>

**v_cvt_f32_bf8**<br>
Convert from a BF8 float input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_bf8_dpp"></a>

**v_cvt_f32_bf8_dpp**<br>
See v_cvt_f32_bf8.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_bf8_sdwa"></a>

**v_cvt_f32_bf8_sdwa**<br>
See v_cvt_f32_bf8.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_f16"></a>

**v_cvt_f32_f16**<br>
Convert from a half-precision float input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_f16_dpp"></a>

**v_cvt_f32_f16_dpp**<br>
See v_cvt_f32_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_f16_sdwa"></a>

**v_cvt_f32_f16_sdwa**<br>
See v_cvt_f32_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_f64"></a>

**v_cvt_f32_f64**<br>
Convert from a double-precision float input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_f64_dpp"></a>

**v_cvt_f32_f64_dpp**<br>
See v_cvt_f32_f64.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_fp8"></a>

**v_cvt_f32_fp8**<br>
Convert from an FP8 float input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_fp8_dpp"></a>

**v_cvt_f32_fp8_dpp**<br>
See v_cvt_f32_fp8.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_fp8_sdwa"></a>

**v_cvt_f32_fp8_sdwa**<br>
See v_cvt_f32_fp8.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_i32"></a>

**v_cvt_f32_i32**<br>
Convert from a signed 32-bit integer input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_i32_dpp"></a>

**v_cvt_f32_i32_dpp**<br>
See v_cvt_f32_i32.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_i32_sdwa"></a>

**v_cvt_f32_i32_sdwa**<br>
See v_cvt_f32_i32.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_u32"></a>

**v_cvt_f32_u32**<br>
Convert from an unsigned 32-bit integer input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_u32_dpp"></a>

**v_cvt_f32_u32_dpp**<br>
See v_cvt_f32_u32.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_u32_sdwa"></a>

**v_cvt_f32_u32_sdwa**<br>
See v_cvt_f32_u32.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte0"></a>

**v_cvt_f32_ubyte0**<br>
Convert an unsigned byte in byte 0 of the input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte0_dpp"></a>

**v_cvt_f32_ubyte0_dpp**<br>
See v_cvt_f32_ubyte0.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte0_sdwa"></a>

**v_cvt_f32_ubyte0_sdwa**<br>
See v_cvt_f32_ubyte0.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte1"></a>

**v_cvt_f32_ubyte1**<br>
Convert an unsigned byte in byte 1 of the input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte1_dpp"></a>

**v_cvt_f32_ubyte1_dpp**<br>
See v_cvt_f32_ubyte1.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte1_sdwa"></a>

**v_cvt_f32_ubyte1_sdwa**<br>
See v_cvt_f32_ubyte1.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte2"></a>

**v_cvt_f32_ubyte2**<br>
Convert an unsigned byte in byte 2 of the input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte2_dpp"></a>

**v_cvt_f32_ubyte2_dpp**<br>
See v_cvt_f32_ubyte2.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte2_sdwa"></a>

**v_cvt_f32_ubyte2_sdwa**<br>
See v_cvt_f32_ubyte2.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte3"></a>

**v_cvt_f32_ubyte3**<br>
Convert an unsigned byte in byte 3 of the input to a single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte3_dpp"></a>

**v_cvt_f32_ubyte3_dpp**<br>
See v_cvt_f32_ubyte3.

<a id="amdgpu_synid_gfx950_op_v_cvt_f32_ubyte3_sdwa"></a>

**v_cvt_f32_ubyte3_sdwa**<br>
See v_cvt_f32_ubyte3.

<a id="amdgpu_synid_gfx950_op_v_cvt_f64_f32"></a>

**v_cvt_f64_f32**<br>
Convert from a single-precision float input to a double-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f64_i32"></a>

**v_cvt_f64_i32**<br>
Convert from a signed 32-bit integer input to a double-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f64_i32_dpp"></a>

**v_cvt_f64_i32_dpp**<br>
See v_cvt_f64_i32.

<a id="amdgpu_synid_gfx950_op_v_cvt_f64_u32"></a>

**v_cvt_f64_u32**<br>
Convert from an unsigned 32-bit integer input to a double-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_f64_u32_dpp"></a>

**v_cvt_f64_u32_dpp**<br>
See v_cvt_f64_u32.

<a id="amdgpu_synid_gfx950_op_v_cvt_flr_i32_f32"></a>

**v_cvt_flr_i32_f32**<br>
Convert from a single-precision float input to a signed 32-bit integer value using round-down semantics (ignore the default rounding mode) and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_flr_i32_f32_dpp"></a>

**v_cvt_flr_i32_f32_dpp**<br>
See v_cvt_flr_i32_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_flr_i32_f32_sdwa"></a>

**v_cvt_flr_i32_f32_sdwa**<br>
See v_cvt_flr_i32_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_i16_f16"></a>

**v_cvt_i16_f16**<br>
Convert from a half-precision float input to a signed 16-bit integer value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_i16_f16_dpp"></a>

**v_cvt_i16_f16_dpp**<br>
See v_cvt_i16_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_i16_f16_sdwa"></a>

**v_cvt_i16_f16_sdwa**<br>
See v_cvt_i16_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_i32_f32"></a>

**v_cvt_i32_f32**<br>
Convert from a single-precision float input to a signed 32-bit integer value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_i32_f32_dpp"></a>

**v_cvt_i32_f32_dpp**<br>
See v_cvt_i32_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_i32_f32_sdwa"></a>

**v_cvt_i32_f32_sdwa**<br>
See v_cvt_i32_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_i32_f64"></a>

**v_cvt_i32_f64**<br>
Convert from a double-precision float input to a signed 32-bit integer value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_i32_f64_dpp"></a>

**v_cvt_i32_f64_dpp**<br>
See v_cvt_i32_f64.

<a id="amdgpu_synid_gfx950_op_v_cvt_norm_i16_f16"></a>

**v_cvt_norm_i16_f16**<br>
Convert from a half-precision float input to a signed normalized short and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_norm_i16_f16_dpp"></a>

**v_cvt_norm_i16_f16_dpp**<br>
See v_cvt_norm_i16_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_norm_i16_f16_sdwa"></a>

**v_cvt_norm_i16_f16_sdwa**<br>
See v_cvt_norm_i16_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_norm_u16_f16"></a>

**v_cvt_norm_u16_f16**<br>
Convert from a half-precision float input to an unsigned normalized short and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_norm_u16_f16_dpp"></a>

**v_cvt_norm_u16_f16_dpp**<br>
See v_cvt_norm_u16_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_norm_u16_f16_sdwa"></a>

**v_cvt_norm_u16_f16_sdwa**<br>
See v_cvt_norm_u16_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_off_f32_i4"></a>

**v_cvt_off_f32_i4**<br>
Convert from a signed 4-bit integer input to a single-precision float value using an offset table and store the result into a vector register.  Used for interpolation in shader. Lookup table on S0[3:0]:@tabbing{16}S0 binary   \tResult\n1000        \t-0.5000f\n1001        \t-0.4375f\n1010        \t-0.3750f\n1011        \t-0.3125f\n1100        \t-0.2500f\n1101        \t-0.1875f\n1110        \t-0.1250f\n1111        \t-0.0625f\n0000        \t+0.0000f\n0001        \t+0.0625f\n0010        \t+0.1250f\n0011        \t+0.1875f\n0100        \t+0.2500f\n0101        \t+0.3125f\n0110        \t+0.3750f\n0111        \t+0.4375f\T@endtabbing

<a id="amdgpu_synid_gfx950_op_v_cvt_off_f32_i4_dpp"></a>

**v_cvt_off_f32_i4_dpp**<br>
See v_cvt_off_f32_i4.

<a id="amdgpu_synid_gfx950_op_v_cvt_off_f32_i4_sdwa"></a>

**v_cvt_off_f32_i4_sdwa**<br>
See v_cvt_off_f32_i4.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_f32_bf8"></a>

**v_cvt_pk_f32_bf8**<br>
Convert from a packed 2-component BF8 float input to a packed single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_f32_bf8_dpp"></a>

**v_cvt_pk_f32_bf8_dpp**<br>
See v_cvt_pk_f32_bf8.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_f32_bf8_sdwa"></a>

**v_cvt_pk_f32_bf8_sdwa**<br>
See v_cvt_pk_f32_bf8.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_f32_fp8"></a>

**v_cvt_pk_f32_fp8**<br>
Convert from a packed 2-component FP8 float input to a packed single-precision float value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_f32_fp8_dpp"></a>

**v_cvt_pk_f32_fp8_dpp**<br>
See v_cvt_pk_f32_fp8.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_f32_fp8_sdwa"></a>

**v_cvt_pk_f32_fp8_sdwa**<br>
See v_cvt_pk_f32_fp8.

<a id="amdgpu_synid_gfx950_op_v_cvt_rpi_i32_f32"></a>

**v_cvt_rpi_i32_f32**<br>
Convert from a single-precision float input to a signed 32-bit integer value using round to nearest integer semantics (ignore the default rounding mode) and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_rpi_i32_f32_dpp"></a>

**v_cvt_rpi_i32_f32_dpp**<br>
See v_cvt_rpi_i32_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_rpi_i32_f32_sdwa"></a>

**v_cvt_rpi_i32_f32_sdwa**<br>
See v_cvt_rpi_i32_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_u16_f16"></a>

**v_cvt_u16_f16**<br>
Convert from a half-precision float input to an unsigned 16-bit integer value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_u16_f16_dpp"></a>

**v_cvt_u16_f16_dpp**<br>
See v_cvt_u16_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_u16_f16_sdwa"></a>

**v_cvt_u16_f16_sdwa**<br>
See v_cvt_u16_f16.

<a id="amdgpu_synid_gfx950_op_v_cvt_u32_f32"></a>

**v_cvt_u32_f32**<br>
Convert from a single-precision float input to an unsigned 32-bit integer value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_u32_f32_dpp"></a>

**v_cvt_u32_f32_dpp**<br>
See v_cvt_u32_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_u32_f32_sdwa"></a>

**v_cvt_u32_f32_sdwa**<br>
See v_cvt_u32_f32.

<a id="amdgpu_synid_gfx950_op_v_cvt_u32_f64"></a>

**v_cvt_u32_f64**<br>
Convert from a double-precision float input to an unsigned 32-bit integer value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_u32_f64_dpp"></a>

**v_cvt_u32_f64_dpp**<br>
See v_cvt_u32_f64.

<a id="amdgpu_synid_gfx950_op_v_exp_f16"></a>

**v_exp_f16**<br>
Calculate 2 raised to the power of the half-precision float input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_exp_f16_dpp"></a>

**v_exp_f16_dpp**<br>
See v_exp_f16.

<a id="amdgpu_synid_gfx950_op_v_exp_f16_sdwa"></a>

**v_exp_f16_sdwa**<br>
See v_exp_f16.

<a id="amdgpu_synid_gfx950_op_v_exp_f32"></a>

**v_exp_f32**<br>
Calculate 2 raised to the power of the single-precision float input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_exp_f32_dpp"></a>

**v_exp_f32_dpp**<br>
See v_exp_f32.

<a id="amdgpu_synid_gfx950_op_v_exp_f32_sdwa"></a>

**v_exp_f32_sdwa**<br>
See v_exp_f32.

<a id="amdgpu_synid_gfx950_op_v_exp_legacy_f32"></a>

**v_exp_legacy_f32**<br>
Power with legacy semantics.

<a id="amdgpu_synid_gfx950_op_v_exp_legacy_f32_dpp"></a>

**v_exp_legacy_f32_dpp**<br>
See v_exp_legacy_f32.

<a id="amdgpu_synid_gfx950_op_v_exp_legacy_f32_sdwa"></a>

**v_exp_legacy_f32_sdwa**<br>
See v_exp_legacy_f32.

<a id="amdgpu_synid_gfx950_op_v_ffbh_i32"></a>

**v_ffbh_i32**<br>
Count the number of leading bits that are the same as the sign bit of a vector input and store the result into a vector register.  Store -1 if all input bits are the same.

<a id="amdgpu_synid_gfx950_op_v_ffbh_i32_dpp"></a>

**v_ffbh_i32_dpp**<br>
See v_ffbh_i32.

<a id="amdgpu_synid_gfx950_op_v_ffbh_i32_sdwa"></a>

**v_ffbh_i32_sdwa**<br>
See v_ffbh_i32.

<a id="amdgpu_synid_gfx950_op_v_ffbh_u32"></a>

**v_ffbh_u32**<br>
Count the number of leading "0" bits before the first "1" in a vector input and store the result into a vector register.  Store -1 if there are no "1" bits.

<a id="amdgpu_synid_gfx950_op_v_ffbh_u32_dpp"></a>

**v_ffbh_u32_dpp**<br>
See v_ffbh_u32.

<a id="amdgpu_synid_gfx950_op_v_ffbh_u32_sdwa"></a>

**v_ffbh_u32_sdwa**<br>
See v_ffbh_u32.

<a id="amdgpu_synid_gfx950_op_v_ffbl_b32"></a>

**v_ffbl_b32**<br>
Count the number of trailing "0" bits before the first "1" in a vector input and store the result into a vector register.  Store -1 if there are no "1" bits in the input.

<a id="amdgpu_synid_gfx950_op_v_ffbl_b32_dpp"></a>

**v_ffbl_b32_dpp**<br>
See v_ffbl_b32.

<a id="amdgpu_synid_gfx950_op_v_ffbl_b32_sdwa"></a>

**v_ffbl_b32_sdwa**<br>
See v_ffbl_b32.

<a id="amdgpu_synid_gfx950_op_v_floor_f16"></a>

**v_floor_f16**<br>
Round the half-precision float input down to previous integer and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_floor_f16_dpp"></a>

**v_floor_f16_dpp**<br>
See v_floor_f16.

<a id="amdgpu_synid_gfx950_op_v_floor_f16_sdwa"></a>

**v_floor_f16_sdwa**<br>
See v_floor_f16.

<a id="amdgpu_synid_gfx950_op_v_floor_f32"></a>

**v_floor_f32**<br>
Round the single-precision float input down to previous integer and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_floor_f32_dpp"></a>

**v_floor_f32_dpp**<br>
See v_floor_f32.

<a id="amdgpu_synid_gfx950_op_v_floor_f32_sdwa"></a>

**v_floor_f32_sdwa**<br>
See v_floor_f32.

<a id="amdgpu_synid_gfx950_op_v_floor_f64"></a>

**v_floor_f64**<br>
Round the double-precision float input down to previous integer and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_floor_f64_dpp"></a>

**v_floor_f64_dpp**<br>
See v_floor_f64.

<a id="amdgpu_synid_gfx950_op_v_fract_f16"></a>

**v_fract_f16**<br>
Compute the fractional portion of a half-precision float input and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_fract_f16_dpp"></a>

**v_fract_f16_dpp**<br>
See v_fract_f16.

<a id="amdgpu_synid_gfx950_op_v_fract_f16_sdwa"></a>

**v_fract_f16_sdwa**<br>
See v_fract_f16.

<a id="amdgpu_synid_gfx950_op_v_fract_f32"></a>

**v_fract_f32**<br>
Compute the fractional portion of a single-precision float input and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_fract_f32_dpp"></a>

**v_fract_f32_dpp**<br>
See v_fract_f32.

<a id="amdgpu_synid_gfx950_op_v_fract_f32_sdwa"></a>

**v_fract_f32_sdwa**<br>
See v_fract_f32.

<a id="amdgpu_synid_gfx950_op_v_fract_f64"></a>

**v_fract_f64**<br>
Compute the fractional portion of a double-precision float input and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_fract_f64_dpp"></a>

**v_fract_f64_dpp**<br>
See v_fract_f64.

<a id="amdgpu_synid_gfx950_op_v_frexp_exp_i16_f16"></a>

**v_frexp_exp_i16_f16**<br>
Extract the exponent of a half-precision float input and store the result as a signed 16-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_frexp_exp_i16_f16_dpp"></a>

**v_frexp_exp_i16_f16_dpp**<br>
See v_frexp_exp_i16_f16.

<a id="amdgpu_synid_gfx950_op_v_frexp_exp_i16_f16_sdwa"></a>

**v_frexp_exp_i16_f16_sdwa**<br>
See v_frexp_exp_i16_f16.

<a id="amdgpu_synid_gfx950_op_v_frexp_exp_i32_f32"></a>

**v_frexp_exp_i32_f32**<br>
Extract the exponent of a single-precision float input and store the result as a signed 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_frexp_exp_i32_f32_dpp"></a>

**v_frexp_exp_i32_f32_dpp**<br>
See v_frexp_exp_i32_f32.

<a id="amdgpu_synid_gfx950_op_v_frexp_exp_i32_f32_sdwa"></a>

**v_frexp_exp_i32_f32_sdwa**<br>
See v_frexp_exp_i32_f32.

<a id="amdgpu_synid_gfx950_op_v_frexp_exp_i32_f64"></a>

**v_frexp_exp_i32_f64**<br>
Extract the exponent of a double-precision float input and store the result as a signed 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_frexp_exp_i32_f64_dpp"></a>

**v_frexp_exp_i32_f64_dpp**<br>
See v_frexp_exp_i32_f64.

<a id="amdgpu_synid_gfx950_op_v_frexp_mant_f16"></a>

**v_frexp_mant_f16**<br>
Extract the binary significand, or mantissa, of a half-precision float input and store the result as a half-precision float into a vector register.

<a id="amdgpu_synid_gfx950_op_v_frexp_mant_f16_dpp"></a>

**v_frexp_mant_f16_dpp**<br>
See v_frexp_mant_f16.

<a id="amdgpu_synid_gfx950_op_v_frexp_mant_f16_sdwa"></a>

**v_frexp_mant_f16_sdwa**<br>
See v_frexp_mant_f16.

<a id="amdgpu_synid_gfx950_op_v_frexp_mant_f32"></a>

**v_frexp_mant_f32**<br>
Extract the binary significand, or mantissa, of a single-precision float input and store the result as a single-precision float into a vector register.

<a id="amdgpu_synid_gfx950_op_v_frexp_mant_f32_dpp"></a>

**v_frexp_mant_f32_dpp**<br>
See v_frexp_mant_f32.

<a id="amdgpu_synid_gfx950_op_v_frexp_mant_f32_sdwa"></a>

**v_frexp_mant_f32_sdwa**<br>
See v_frexp_mant_f32.

<a id="amdgpu_synid_gfx950_op_v_frexp_mant_f64"></a>

**v_frexp_mant_f64**<br>
Extract the binary significand, or mantissa, of a double-precision float input and store the result as a double-precision float into a vector register.

<a id="amdgpu_synid_gfx950_op_v_frexp_mant_f64_dpp"></a>

**v_frexp_mant_f64_dpp**<br>
See v_frexp_mant_f64.

<a id="amdgpu_synid_gfx950_op_v_log_f16"></a>

**v_log_f16**<br>
Calculate the base 2 logarithm of the half-precision float input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_log_f16_dpp"></a>

**v_log_f16_dpp**<br>
See v_log_f16.

<a id="amdgpu_synid_gfx950_op_v_log_f16_sdwa"></a>

**v_log_f16_sdwa**<br>
See v_log_f16.

<a id="amdgpu_synid_gfx950_op_v_log_f32"></a>

**v_log_f32**<br>
Calculate the base 2 logarithm of the single-precision float input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_log_f32_dpp"></a>

**v_log_f32_dpp**<br>
See v_log_f32.

<a id="amdgpu_synid_gfx950_op_v_log_f32_sdwa"></a>

**v_log_f32_sdwa**<br>
See v_log_f32.

<a id="amdgpu_synid_gfx950_op_v_log_legacy_f32"></a>

**v_log_legacy_f32**<br>
Base 2 logarithm with legacy semantics.

<a id="amdgpu_synid_gfx950_op_v_log_legacy_f32_dpp"></a>

**v_log_legacy_f32_dpp**<br>
See v_log_legacy_f32.

<a id="amdgpu_synid_gfx950_op_v_log_legacy_f32_sdwa"></a>

**v_log_legacy_f32_sdwa**<br>
See v_log_legacy_f32.

<a id="amdgpu_synid_gfx950_op_v_mov_b32"></a>

**v_mov_b32**<br>
Move 32-bit data from a vector input into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mov_b32_dpp"></a>

**v_mov_b32_dpp**<br>
See v_mov_b32.

<a id="amdgpu_synid_gfx950_op_v_mov_b32_sdwa"></a>

**v_mov_b32_sdwa**<br>
See v_mov_b32.

<a id="amdgpu_synid_gfx950_op_v_mov_b64"></a>

**v_mov_b64**<br>
Move data from a 64-bit vector input into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mov_b64_dpp"></a>

**v_mov_b64_dpp**<br>
See v_mov_b64.

<a id="amdgpu_synid_gfx950_op_v_mov_b64_sdwa"></a>

**v_mov_b64_sdwa**<br>
See v_mov_b64.

<a id="amdgpu_synid_gfx950_op_v_nop"></a>

**v_nop**<br>
Do nothing.

<a id="amdgpu_synid_gfx950_op_v_nop_dpp"></a>

**v_nop_dpp**<br>
See v_nop.

<a id="amdgpu_synid_gfx950_op_v_nop_sdwa"></a>

**v_nop_sdwa**<br>
See v_nop.

<a id="amdgpu_synid_gfx950_op_v_not_b32"></a>

**v_not_b32**<br>
Calculate bitwise negation on a vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_not_b32_dpp"></a>

**v_not_b32_dpp**<br>
See v_not_b32.

<a id="amdgpu_synid_gfx950_op_v_not_b32_sdwa"></a>

**v_not_b32_sdwa**<br>
See v_not_b32.

<a id="amdgpu_synid_gfx950_op_v_permlane16_swap_b32"></a>

**v_permlane16_swap_b32**<br>
Swap data between two vector registers.  Odd rows of the first operand are swapped with even rows of the second operand (one row is 16 lanes).

<a id="amdgpu_synid_gfx950_op_v_permlane32_swap_b32"></a>

**v_permlane32_swap_b32**<br>
Swap data between two vector registers.  Rows 2 and 3 of the first operand are swapped with rows 0 and 1 of the second operand (one row is 16 lanes).

<a id="amdgpu_synid_gfx950_op_v_prng_b32"></a>

**v_prng_b32**<br>
Generate a pseudorandom number using an LFSR (linear feedback shift register) seeded with the vector input, then store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_prng_b32_dpp"></a>

**v_prng_b32_dpp**<br>
See v_prng_b32.

<a id="amdgpu_synid_gfx950_op_v_prng_b32_sdwa"></a>

**v_prng_b32_sdwa**<br>
See v_prng_b32.

<a id="amdgpu_synid_gfx950_op_v_rcp_f16"></a>

**v_rcp_f16**<br>
Calculate the reciprocal of the half-precision float input using IEEE rules and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_rcp_f16_dpp"></a>

**v_rcp_f16_dpp**<br>
See v_rcp_f16.

<a id="amdgpu_synid_gfx950_op_v_rcp_f16_sdwa"></a>

**v_rcp_f16_sdwa**<br>
See v_rcp_f16.

<a id="amdgpu_synid_gfx950_op_v_rcp_f32"></a>

**v_rcp_f32**<br>
Calculate the reciprocal of the single-precision float input using IEEE rules and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_rcp_f32_dpp"></a>

**v_rcp_f32_dpp**<br>
See v_rcp_f32.

<a id="amdgpu_synid_gfx950_op_v_rcp_f32_sdwa"></a>

**v_rcp_f32_sdwa**<br>
See v_rcp_f32.

<a id="amdgpu_synid_gfx950_op_v_rcp_f64"></a>

**v_rcp_f64**<br>
Calculate the reciprocal of the double-precision float input using IEEE rules and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_rcp_iflag_f32"></a>

**v_rcp_iflag_f32**<br>
Calculate the reciprocal of the vector float input in a manner suitable for integer division and store the result into a vector register. This opcode is intended for use as part of an integer division macro.

<a id="amdgpu_synid_gfx950_op_v_rcp_iflag_f32_dpp"></a>

**v_rcp_iflag_f32_dpp**<br>
See v_rcp_iflag_f32.

<a id="amdgpu_synid_gfx950_op_v_rcp_iflag_f32_sdwa"></a>

**v_rcp_iflag_f32_sdwa**<br>
See v_rcp_iflag_f32.

<a id="amdgpu_synid_gfx950_op_v_readfirstlane_b32"></a>

**v_readfirstlane_b32**<br>
Read the scalar value in the lowest active lane of the input vector register and store it into a scalar register.

<a id="amdgpu_synid_gfx950_op_v_rndne_f16"></a>

**v_rndne_f16**<br>
Round the half-precision float input to the nearest even integer and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_rndne_f16_dpp"></a>

**v_rndne_f16_dpp**<br>
See v_rndne_f16.

<a id="amdgpu_synid_gfx950_op_v_rndne_f16_sdwa"></a>

**v_rndne_f16_sdwa**<br>
See v_rndne_f16.

<a id="amdgpu_synid_gfx950_op_v_rndne_f32"></a>

**v_rndne_f32**<br>
Round the single-precision float input to the nearest even integer and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_rndne_f32_dpp"></a>

**v_rndne_f32_dpp**<br>
See v_rndne_f32.

<a id="amdgpu_synid_gfx950_op_v_rndne_f32_sdwa"></a>

**v_rndne_f32_sdwa**<br>
See v_rndne_f32.

<a id="amdgpu_synid_gfx950_op_v_rndne_f64"></a>

**v_rndne_f64**<br>
Round the double-precision float input to the nearest even integer and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_rsq_f16"></a>

**v_rsq_f16**<br>
Calculate the reciprocal of the square root of the half-precision float input using IEEE rules and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_rsq_f16_dpp"></a>

**v_rsq_f16_dpp**<br>
See v_rsq_f16.

<a id="amdgpu_synid_gfx950_op_v_rsq_f16_sdwa"></a>

**v_rsq_f16_sdwa**<br>
See v_rsq_f16.

<a id="amdgpu_synid_gfx950_op_v_rsq_f32"></a>

**v_rsq_f32**<br>
Calculate the reciprocal of the square root of the single-precision float input using IEEE rules and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_rsq_f32_dpp"></a>

**v_rsq_f32_dpp**<br>
See v_rsq_f32.

<a id="amdgpu_synid_gfx950_op_v_rsq_f32_sdwa"></a>

**v_rsq_f32_sdwa**<br>
See v_rsq_f32.

<a id="amdgpu_synid_gfx950_op_v_rsq_f64"></a>

**v_rsq_f64**<br>
Calculate the reciprocal of the square root of the double-precision float input using IEEE rules and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sat_pk_u8_i16"></a>

**v_sat_pk_u8_i16**<br>
Given 2 signed 16-bit integer inputs, saturate each input over an unsigned 8-bit integer range, pack the resulting values into a packed 16-bit value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sat_pk_u8_i16_dpp"></a>

**v_sat_pk_u8_i16_dpp**<br>
See v_sat_pk_u8_i16.

<a id="amdgpu_synid_gfx950_op_v_sat_pk_u8_i16_sdwa"></a>

**v_sat_pk_u8_i16_sdwa**<br>
See v_sat_pk_u8_i16.

<a id="amdgpu_synid_gfx950_op_v_screen_partition_4se_b32"></a>

**v_screen_partition_4se_b32**<br>
4SE version of LUT instruction for screen partitioning/filtering.  This opcode is intended to help accelerate screen partitioning in the 4SE case only.  2SE and 1SE cases use normal ALU instructions.\fThis opcode returns a 4-bit bitmask indicating which SE backends are covered by a rectangle from (x_min, y_min) to (x_max, y_max).  With 32-pixel tiles the SE for (x, y) is given by @code { x[5] ^ y[6], y[5] ^ x[6] } @text. This formula can be used to determine which SEs are covered by a larger rectangle.\fThe primitive shader must perform the following operation before the opcode is called.\f1.  Compute the bounding box of the primitive (x_min, y_min) (upper left) and (x_max, y_max) (lower right), in pixels.\f2.  Check for any extents that do not need to use the opcode --- if @code ((x_max/32 - x_min/32 >= 3) @text OR @code ((y_max/32 - y_min/32 >= 3) @text (tile size of 32) then all backends are covered.\f3.  Call the opcode with this 8 bit select: @code { x_min[6:5], y_min[6:5], x_max[6:5], y_max[6:5] } @text.\f4. The opcode returns a 4 bit mask indicating which backends are covered, where bit 0 indicates SE0 is covered and bit 3 indicates SE3 is covered.\f@code TABLE:\n \t0x1, 0x3, 0x7, 0xf, 0x5, 0xf, 0xf, 0xf, 0x7, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf,\n \t0xf, 0x2, 0x6, 0xe, 0xf, 0xa, 0xf, 0xf, 0xf, 0xb, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf,\n \t0xd, 0xf, 0x4, 0xc, 0xf, 0xf, 0x5, 0xf, 0xf, 0xf, 0xd, 0xf, 0xf, 0xf, 0xf, 0xf,\n \t0x9, 0xb, 0xf, 0x8, 0xf, 0xf, 0xf, 0xa, 0xf, 0xf, 0xf, 0xe, 0xf, 0xf, 0xf, 0xf,\n \t0xf, 0xf, 0xf, 0xf, 0x4, 0xc, 0xd, 0xf, 0x6, 0xf, 0xf, 0xf, 0xe, 0xf, 0xf, 0xf,\n \t0xf, 0xf, 0xf, 0xf, 0xf, 0x8, 0x9, 0xb, 0xf, 0x9, 0x9, 0xf, 0xf, 0xd, 0xf, 0xf,\n \t0xf, 0xf, 0xf, 0xf, 0x7, 0xf, 0x1, 0x3, 0xf, 0xf, 0x9, 0xf, 0xf, 0xf, 0xb, 0xf,\n \t0xf, 0xf, 0xf, 0xf, 0x6, 0xe, 0xf, 0x2, 0x6, 0xf, 0xf, 0x6, 0xf, 0xf, 0xf, 0x7,\n \t0xb, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf, 0x2, 0x3, 0xb, 0xf, 0xa, 0xf, 0xf, 0xf,\n \t0xf, 0x7, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf, 0x1, 0x9, 0xd, 0xf, 0x5, 0xf, 0xf,\n \t0xf, 0xf, 0xe, 0xf, 0xf, 0xf, 0xf, 0xf, 0xe, 0xf, 0x8, 0xc, 0xf, 0xf, 0xa, 0xf,\n \t0xf, 0xf, 0xf, 0xd, 0xf, 0xf, 0xf, 0xf, 0x6, 0x7, 0xf, 0x4, 0xf, 0xf, 0xf, 0x5,\n \t0x9, 0xf, 0xf, 0xf, 0xd, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf, 0x8, 0xc, 0xe, 0xf,\n \t0xf, 0x6, 0x6, 0xf, 0xf, 0xe, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf, 0xf, 0x4, 0x6, 0x7,\n \t0xf, 0xf, 0x6, 0xf, 0xf, 0xf, 0x7, 0xf, 0xf, 0xf, 0xf, 0xf, 0xb, 0xf, 0x2, 0x3,\n \t0x9, 0xf, 0xf, 0x9, 0xf, 0xf, 0xf, 0xb, 0xf, 0xf, 0xf, 0xf, 0x9, 0xd, 0xf, 0x1 @text

<a id="amdgpu_synid_gfx950_op_v_screen_partition_4se_b32_dpp"></a>

**v_screen_partition_4se_b32_dpp**<br>
See v_screen_partition_4se_b32.

<a id="amdgpu_synid_gfx950_op_v_screen_partition_4se_b32_sdwa"></a>

**v_screen_partition_4se_b32_sdwa**<br>
See v_screen_partition_4se_b32.

<a id="amdgpu_synid_gfx950_op_v_sin_f16"></a>

**v_sin_f16**<br>
Calculate the trigonometric sine of a half-precision float value using IEEE rules and store the result into a vector register.  The operand is calculated by scaling the vector input by 2 PI.

<a id="amdgpu_synid_gfx950_op_v_sin_f16_dpp"></a>

**v_sin_f16_dpp**<br>
See v_sin_f16.

<a id="amdgpu_synid_gfx950_op_v_sin_f16_sdwa"></a>

**v_sin_f16_sdwa**<br>
See v_sin_f16.

<a id="amdgpu_synid_gfx950_op_v_sin_f32"></a>

**v_sin_f32**<br>
Calculate the trigonometric sine of a single-precision float value using IEEE rules and store the result into a vector register.  The operand is calculated by scaling the vector input by 2 PI.

<a id="amdgpu_synid_gfx950_op_v_sin_f32_dpp"></a>

**v_sin_f32_dpp**<br>
See v_sin_f32.

<a id="amdgpu_synid_gfx950_op_v_sin_f32_sdwa"></a>

**v_sin_f32_sdwa**<br>
See v_sin_f32.

<a id="amdgpu_synid_gfx950_op_v_sqrt_f16"></a>

**v_sqrt_f16**<br>
Calculate the square root of the half-precision float input using IEEE rules and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sqrt_f16_dpp"></a>

**v_sqrt_f16_dpp**<br>
See v_sqrt_f16.

<a id="amdgpu_synid_gfx950_op_v_sqrt_f16_sdwa"></a>

**v_sqrt_f16_sdwa**<br>
See v_sqrt_f16.

<a id="amdgpu_synid_gfx950_op_v_sqrt_f32"></a>

**v_sqrt_f32**<br>
Calculate the square root of the single-precision float input using IEEE rules and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sqrt_f32_dpp"></a>

**v_sqrt_f32_dpp**<br>
See v_sqrt_f32.

<a id="amdgpu_synid_gfx950_op_v_sqrt_f32_sdwa"></a>

**v_sqrt_f32_sdwa**<br>
See v_sqrt_f32.

<a id="amdgpu_synid_gfx950_op_v_sqrt_f64"></a>

**v_sqrt_f64**<br>
Calculate the square root of the double-precision float input using IEEE rules and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_swap_b32"></a>

**v_swap_b32**<br>
Swap the values in two vector registers.

<a id="amdgpu_synid_gfx950_op_v_trunc_f16"></a>

**v_trunc_f16**<br>
Compute the integer part of a half-precision float input using round toward zero semantics and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_trunc_f16_dpp"></a>

**v_trunc_f16_dpp**<br>
See v_trunc_f16.

<a id="amdgpu_synid_gfx950_op_v_trunc_f16_sdwa"></a>

**v_trunc_f16_sdwa**<br>
See v_trunc_f16.

<a id="amdgpu_synid_gfx950_op_v_trunc_f32"></a>

**v_trunc_f32**<br>
Compute the integer part of a single-precision float input using round toward zero semantics and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_trunc_f32_dpp"></a>

**v_trunc_f32_dpp**<br>
See v_trunc_f32.

<a id="amdgpu_synid_gfx950_op_v_trunc_f32_sdwa"></a>

**v_trunc_f32_sdwa**<br>
See v_trunc_f32.

<a id="amdgpu_synid_gfx950_op_v_trunc_f64"></a>

**v_trunc_f64**<br>
Compute the integer part of a double-precision float input using round toward zero semantics and store the result in floating point format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_trunc_f64_dpp"></a>

**v_trunc_f64_dpp**<br>
See v_trunc_f64.

## VOP2

<a id="amdgpu_synid_gfx950_op_v_add_co_u32"></a>

**v_add_co_u32**<br>
Add two unsigned 32-bit integer inputs, store the result into a vector register and store the carry-out mask into a scalar register.

<a id="amdgpu_synid_gfx950_op_v_add_co_u32_dpp"></a>

**v_add_co_u32_dpp**<br>
See v_add_co_u32.

<a id="amdgpu_synid_gfx950_op_v_add_co_u32_sdwa"></a>

**v_add_co_u32_sdwa**<br>
See v_add_co_u32.

<a id="amdgpu_synid_gfx950_op_v_add_f16"></a>

**v_add_f16**<br>
Add two floating point inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_add_f16_dpp"></a>

**v_add_f16_dpp**<br>
See v_add_f16.

<a id="amdgpu_synid_gfx950_op_v_add_f16_sdwa"></a>

**v_add_f16_sdwa**<br>
See v_add_f16.

<a id="amdgpu_synid_gfx950_op_v_add_f32"></a>

**v_add_f32**<br>
Add two floating point inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_add_f32_dpp"></a>

**v_add_f32_dpp**<br>
See v_add_f32.

<a id="amdgpu_synid_gfx950_op_v_add_f32_sdwa"></a>

**v_add_f32_sdwa**<br>
See v_add_f32.

<a id="amdgpu_synid_gfx950_op_v_add_u16"></a>

**v_add_u16**<br>
Add two unsigned 16-bit integer inputs and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_add_u16_dpp"></a>

**v_add_u16_dpp**<br>
See v_add_u16.

<a id="amdgpu_synid_gfx950_op_v_add_u16_sdwa"></a>

**v_add_u16_sdwa**<br>
See v_add_u16.

<a id="amdgpu_synid_gfx950_op_v_add_u32"></a>

**v_add_u32**<br>
Add two unsigned 32-bit integer inputs and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_add_u32_dpp"></a>

**v_add_u32_dpp**<br>
See v_add_u32.

<a id="amdgpu_synid_gfx950_op_v_add_u32_sdwa"></a>

**v_add_u32_sdwa**<br>
See v_add_u32.

<a id="amdgpu_synid_gfx950_op_v_addc_co_u32"></a>

**v_addc_co_u32**<br>
Add two unsigned 32-bit integer inputs and a bit from a carry-in mask, store the result into a vector register and store the carry-out mask into a scalar register.

<a id="amdgpu_synid_gfx950_op_v_addc_co_u32_dpp"></a>

**v_addc_co_u32_dpp**<br>
See v_addc_co_u32.

<a id="amdgpu_synid_gfx950_op_v_addc_co_u32_sdwa"></a>

**v_addc_co_u32_sdwa**<br>
See v_addc_co_u32.

<a id="amdgpu_synid_gfx950_op_v_and_b32"></a>

**v_and_b32**<br>
Calculate bitwise AND on two vector inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_and_b32_dpp"></a>

**v_and_b32_dpp**<br>
See v_and_b32.

<a id="amdgpu_synid_gfx950_op_v_and_b32_sdwa"></a>

**v_and_b32_sdwa**<br>
See v_and_b32.

<a id="amdgpu_synid_gfx950_op_v_ashrrev_i16"></a>

**v_ashrrev_i16**<br>
Given a shift count in the <i>first</i> vector input, calculate the arithmetic shift right (preserving sign bit) of the <i>second</i> vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ashrrev_i16_dpp"></a>

**v_ashrrev_i16_dpp**<br>
See v_ashrrev_i16.

<a id="amdgpu_synid_gfx950_op_v_ashrrev_i16_sdwa"></a>

**v_ashrrev_i16_sdwa**<br>
See v_ashrrev_i16.

<a id="amdgpu_synid_gfx950_op_v_ashrrev_i32"></a>

**v_ashrrev_i32**<br>
Given a shift count in the <i>first</i> vector input, calculate the arithmetic shift right (preserving sign bit) of the <i>second</i> vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ashrrev_i32_dpp"></a>

**v_ashrrev_i32_dpp**<br>
See v_ashrrev_i32.

<a id="amdgpu_synid_gfx950_op_v_ashrrev_i32_sdwa"></a>

**v_ashrrev_i32_sdwa**<br>
See v_ashrrev_i32.

<a id="amdgpu_synid_gfx950_op_v_cndmask_b32"></a>

**v_cndmask_b32**<br>
Copy data from one of two inputs based on the per-lane condition code and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cndmask_b32_dpp"></a>

**v_cndmask_b32_dpp**<br>
See v_cndmask_b32.

<a id="amdgpu_synid_gfx950_op_v_cndmask_b32_sdwa"></a>

**v_cndmask_b32_sdwa**<br>
See v_cndmask_b32.

<a id="amdgpu_synid_gfx950_op_v_dot2c_f32_bf16"></a>

**v_dot2c_f32_bf16**<br>
Compute the dot product of two packed 2-D BF16 float inputs in the single-precision float domain and accumulate with the single-precision float value in the destination register.

<a id="amdgpu_synid_gfx950_op_v_dot2c_f32_bf16_dpp"></a>

**v_dot2c_f32_bf16_dpp**<br>
See v_dot2c_f32_bf16.

<a id="amdgpu_synid_gfx950_op_v_dot2c_f32_f16"></a>

**v_dot2c_f32_f16**<br>
Compute the dot product of two packed 2-D half-precision float inputs in the single-precision float domain and accumulate with the single-precision float value in the destination register.

<a id="amdgpu_synid_gfx950_op_v_dot2c_f32_f16_dpp"></a>

**v_dot2c_f32_f16_dpp**<br>
See v_dot2c_f32_f16.

<a id="amdgpu_synid_gfx950_op_v_dot2c_i32_i16"></a>

**v_dot2c_i32_i16**<br>
Compute the dot product of two packed 2-D signed 16-bit integer inputs in the signed 32-bit integer domain and accumulate with the signed 32-bit integer value in the destination register.

<a id="amdgpu_synid_gfx950_op_v_dot2c_i32_i16_dpp"></a>

**v_dot2c_i32_i16_dpp**<br>
See v_dot2c_i32_i16.

<a id="amdgpu_synid_gfx950_op_v_dot4c_i32_i8"></a>

**v_dot4c_i32_i8**<br>
Compute the dot product of two packed 4-D signed 8-bit integer inputs in the signed 32-bit integer domain and accumulate with the signed 32-bit integer value in the destination register.

<a id="amdgpu_synid_gfx950_op_v_dot4c_i32_i8_dpp"></a>

**v_dot4c_i32_i8_dpp**<br>
See v_dot4c_i32_i8.

<a id="amdgpu_synid_gfx950_op_v_dot8c_i32_i4"></a>

**v_dot8c_i32_i4**<br>
Compute the dot product of two packed 8-D signed 4-bit integer inputs in the signed 32-bit integer domain and accumulate with the signed 32-bit integer value in the destination register.

<a id="amdgpu_synid_gfx950_op_v_dot8c_i32_i4_dpp"></a>

**v_dot8c_i32_i4_dpp**<br>
See v_dot8c_i32_i4.

<a id="amdgpu_synid_gfx950_op_v_fmaak_f32"></a>

**v_fmaak_f32**<br>
Multiply two single-precision float inputs and add a literal constant using fused multiply add, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_fmac_f32"></a>

**v_fmac_f32**<br>
Multiply two single-precision float inputs and accumulate the result into the destination register using fused multiply add.

<a id="amdgpu_synid_gfx950_op_v_fmac_f32_dpp"></a>

**v_fmac_f32_dpp**<br>
See v_fmac_f32.

<a id="amdgpu_synid_gfx950_op_v_fmac_f64"></a>

**v_fmac_f64**<br>
Multiply two floating point inputs and accumulate the result into the destination register using fused multiply add.

<a id="amdgpu_synid_gfx950_op_v_fmac_f64_dpp"></a>

**v_fmac_f64_dpp**<br>
See v_fmac_f64.

<a id="amdgpu_synid_gfx950_op_v_fmamk_f32"></a>

**v_fmamk_f32**<br>
Multiply a single-precision float input with a literal constant and add a second single-precision float input using fused multiply add, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ldexp_f16"></a>

**v_ldexp_f16**<br>
Multiply the first input, a floating point value, by an integral power of 2 specified in the second input, a signed integer value, and store the floating point result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ldexp_f16_dpp"></a>

**v_ldexp_f16_dpp**<br>
See v_ldexp_f16.

<a id="amdgpu_synid_gfx950_op_v_ldexp_f16_sdwa"></a>

**v_ldexp_f16_sdwa**<br>
See v_ldexp_f16.

<a id="amdgpu_synid_gfx950_op_v_lshlrev_b16"></a>

**v_lshlrev_b16**<br>
Given a shift count in the <i>first</i> vector input, calculate the logical shift left of the <i>second</i> vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_lshlrev_b16_dpp"></a>

**v_lshlrev_b16_dpp**<br>
See v_lshlrev_b16.

<a id="amdgpu_synid_gfx950_op_v_lshlrev_b16_sdwa"></a>

**v_lshlrev_b16_sdwa**<br>
See v_lshlrev_b16.

<a id="amdgpu_synid_gfx950_op_v_lshlrev_b32"></a>

**v_lshlrev_b32**<br>
Given a shift count in the <i>first</i> vector input, calculate the logical shift left of the <i>second</i> vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_lshlrev_b32_dpp"></a>

**v_lshlrev_b32_dpp**<br>
See v_lshlrev_b32.

<a id="amdgpu_synid_gfx950_op_v_lshlrev_b32_sdwa"></a>

**v_lshlrev_b32_sdwa**<br>
See v_lshlrev_b32.

<a id="amdgpu_synid_gfx950_op_v_lshrrev_b16"></a>

**v_lshrrev_b16**<br>
Given a shift count in the <i>first</i> vector input, calculate the logical shift right of the <i>second</i> vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_lshrrev_b16_dpp"></a>

**v_lshrrev_b16_dpp**<br>
See v_lshrrev_b16.

<a id="amdgpu_synid_gfx950_op_v_lshrrev_b16_sdwa"></a>

**v_lshrrev_b16_sdwa**<br>
See v_lshrrev_b16.

<a id="amdgpu_synid_gfx950_op_v_lshrrev_b32"></a>

**v_lshrrev_b32**<br>
Given a shift count in the <i>first</i> vector input, calculate the logical shift right of the <i>second</i> vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_lshrrev_b32_dpp"></a>

**v_lshrrev_b32_dpp**<br>
See v_lshrrev_b32.

<a id="amdgpu_synid_gfx950_op_v_lshrrev_b32_sdwa"></a>

**v_lshrrev_b32_sdwa**<br>
See v_lshrrev_b32.

<a id="amdgpu_synid_gfx950_op_v_mac_f16"></a>

**v_mac_f16**<br>
Multiply two floating point inputs and accumulate the result into the destination register. Implements IEEE rules and non-standard rule for OPSEL.

<a id="amdgpu_synid_gfx950_op_v_mac_f16_dpp"></a>

**v_mac_f16_dpp**<br>
See v_mac_f16.

<a id="amdgpu_synid_gfx950_op_v_madak_f16"></a>

**v_madak_f16**<br>
Multiply two floating point inputs and add a literal constant, and store the result into a vector register. Implements IEEE rules.

<a id="amdgpu_synid_gfx950_op_v_madmk_f16"></a>

**v_madmk_f16**<br>
Multiply a floating point input with a literal constant and add a second floating point input, and store the result into a vector register. Implements IEEE rules.

<a id="amdgpu_synid_gfx950_op_v_max_f16"></a>

**v_max_f16**<br>
Select the maximum of two half-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max_f16_dpp"></a>

**v_max_f16_dpp**<br>
See v_max_f16.

<a id="amdgpu_synid_gfx950_op_v_max_f16_sdwa"></a>

**v_max_f16_sdwa**<br>
See v_max_f16.

<a id="amdgpu_synid_gfx950_op_v_max_f32"></a>

**v_max_f32**<br>
Select the maximum of two single-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max_f32_dpp"></a>

**v_max_f32_dpp**<br>
See v_max_f32.

<a id="amdgpu_synid_gfx950_op_v_max_f32_sdwa"></a>

**v_max_f32_sdwa**<br>
See v_max_f32.

<a id="amdgpu_synid_gfx950_op_v_max_i16"></a>

**v_max_i16**<br>
Select the maximum of two signed 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max_i16_dpp"></a>

**v_max_i16_dpp**<br>
See v_max_i16.

<a id="amdgpu_synid_gfx950_op_v_max_i16_sdwa"></a>

**v_max_i16_sdwa**<br>
See v_max_i16.

<a id="amdgpu_synid_gfx950_op_v_max_i32"></a>

**v_max_i32**<br>
Select the maximum of two signed 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max_i32_dpp"></a>

**v_max_i32_dpp**<br>
See v_max_i32.

<a id="amdgpu_synid_gfx950_op_v_max_i32_sdwa"></a>

**v_max_i32_sdwa**<br>
See v_max_i32.

<a id="amdgpu_synid_gfx950_op_v_max_u16"></a>

**v_max_u16**<br>
Select the maximum of two unsigned 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max_u16_dpp"></a>

**v_max_u16_dpp**<br>
See v_max_u16.

<a id="amdgpu_synid_gfx950_op_v_max_u16_sdwa"></a>

**v_max_u16_sdwa**<br>
See v_max_u16.

<a id="amdgpu_synid_gfx950_op_v_max_u32"></a>

**v_max_u32**<br>
Select the maximum of two unsigned 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max_u32_dpp"></a>

**v_max_u32_dpp**<br>
See v_max_u32.

<a id="amdgpu_synid_gfx950_op_v_max_u32_sdwa"></a>

**v_max_u32_sdwa**<br>
See v_max_u32.

<a id="amdgpu_synid_gfx950_op_v_min_f16"></a>

**v_min_f16**<br>
Select the minimum of two half-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min_f16_dpp"></a>

**v_min_f16_dpp**<br>
See v_min_f16.

<a id="amdgpu_synid_gfx950_op_v_min_f16_sdwa"></a>

**v_min_f16_sdwa**<br>
See v_min_f16.

<a id="amdgpu_synid_gfx950_op_v_min_f32"></a>

**v_min_f32**<br>
Select the minimum of two single-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min_f32_dpp"></a>

**v_min_f32_dpp**<br>
See v_min_f32.

<a id="amdgpu_synid_gfx950_op_v_min_f32_sdwa"></a>

**v_min_f32_sdwa**<br>
See v_min_f32.

<a id="amdgpu_synid_gfx950_op_v_min_i16"></a>

**v_min_i16**<br>
Select the minimum of two signed 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min_i16_dpp"></a>

**v_min_i16_dpp**<br>
See v_min_i16.

<a id="amdgpu_synid_gfx950_op_v_min_i16_sdwa"></a>

**v_min_i16_sdwa**<br>
See v_min_i16.

<a id="amdgpu_synid_gfx950_op_v_min_i32"></a>

**v_min_i32**<br>
Select the minimum of two signed 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min_i32_dpp"></a>

**v_min_i32_dpp**<br>
See v_min_i32.

<a id="amdgpu_synid_gfx950_op_v_min_i32_sdwa"></a>

**v_min_i32_sdwa**<br>
See v_min_i32.

<a id="amdgpu_synid_gfx950_op_v_min_u16"></a>

**v_min_u16**<br>
Select the minimum of two unsigned 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min_u16_dpp"></a>

**v_min_u16_dpp**<br>
See v_min_u16.

<a id="amdgpu_synid_gfx950_op_v_min_u16_sdwa"></a>

**v_min_u16_sdwa**<br>
See v_min_u16.

<a id="amdgpu_synid_gfx950_op_v_min_u32"></a>

**v_min_u32**<br>
Select the minimum of two unsigned 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min_u32_dpp"></a>

**v_min_u32_dpp**<br>
See v_min_u32.

<a id="amdgpu_synid_gfx950_op_v_min_u32_sdwa"></a>

**v_min_u32_sdwa**<br>
See v_min_u32.

<a id="amdgpu_synid_gfx950_op_v_mul_f16"></a>

**v_mul_f16**<br>
Multiply two floating point inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_f16_dpp"></a>

**v_mul_f16_dpp**<br>
See v_mul_f16.

<a id="amdgpu_synid_gfx950_op_v_mul_f16_sdwa"></a>

**v_mul_f16_sdwa**<br>
See v_mul_f16.

<a id="amdgpu_synid_gfx950_op_v_mul_f32"></a>

**v_mul_f32**<br>
Multiply two floating point inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_f32_dpp"></a>

**v_mul_f32_dpp**<br>
See v_mul_f32.

<a id="amdgpu_synid_gfx950_op_v_mul_f32_sdwa"></a>

**v_mul_f32_sdwa**<br>
See v_mul_f32.

<a id="amdgpu_synid_gfx950_op_v_mul_hi_i32_i24"></a>

**v_mul_hi_i32_i24**<br>
Multiply two signed 24-bit integer inputs and store the high 32 bits of the result as a signed 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_hi_i32_i24_dpp"></a>

**v_mul_hi_i32_i24_dpp**<br>
See v_mul_hi_i32_i24.

<a id="amdgpu_synid_gfx950_op_v_mul_hi_i32_i24_sdwa"></a>

**v_mul_hi_i32_i24_sdwa**<br>
See v_mul_hi_i32_i24.

<a id="amdgpu_synid_gfx950_op_v_mul_hi_u32_u24"></a>

**v_mul_hi_u32_u24**<br>
Multiply two unsigned 24-bit integer inputs and store the high 32 bits of the result as an unsigned 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_hi_u32_u24_dpp"></a>

**v_mul_hi_u32_u24_dpp**<br>
See v_mul_hi_u32_u24.

<a id="amdgpu_synid_gfx950_op_v_mul_hi_u32_u24_sdwa"></a>

**v_mul_hi_u32_u24_sdwa**<br>
See v_mul_hi_u32_u24.

<a id="amdgpu_synid_gfx950_op_v_mul_i32_i24"></a>

**v_mul_i32_i24**<br>
Multiply two signed 24-bit integer  inputs and store the result as a signed 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_i32_i24_dpp"></a>

**v_mul_i32_i24_dpp**<br>
See v_mul_i32_i24.

<a id="amdgpu_synid_gfx950_op_v_mul_i32_i24_sdwa"></a>

**v_mul_i32_i24_sdwa**<br>
See v_mul_i32_i24.

<a id="amdgpu_synid_gfx950_op_v_mul_lo_u16"></a>

**v_mul_lo_u16**<br>
Multiply two unsigned 16-bit integer inputs and store the low bits of the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_lo_u16_dpp"></a>

**v_mul_lo_u16_dpp**<br>
See v_mul_lo_u16.

<a id="amdgpu_synid_gfx950_op_v_mul_lo_u16_sdwa"></a>

**v_mul_lo_u16_sdwa**<br>
See v_mul_lo_u16.

<a id="amdgpu_synid_gfx950_op_v_mul_u32_u24"></a>

**v_mul_u32_u24**<br>
Multiply two unsigned 24-bit integer  inputs and store the result as an unsigned 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_u32_u24_dpp"></a>

**v_mul_u32_u24_dpp**<br>
See v_mul_u32_u24.

<a id="amdgpu_synid_gfx950_op_v_mul_u32_u24_sdwa"></a>

**v_mul_u32_u24_sdwa**<br>
See v_mul_u32_u24.

<a id="amdgpu_synid_gfx950_op_v_or_b32"></a>

**v_or_b32**<br>
Calculate bitwise OR on two vector inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_or_b32_dpp"></a>

**v_or_b32_dpp**<br>
See v_or_b32.

<a id="amdgpu_synid_gfx950_op_v_or_b32_sdwa"></a>

**v_or_b32_sdwa**<br>
See v_or_b32.

<a id="amdgpu_synid_gfx950_op_v_pk_fmac_f16"></a>

**v_pk_fmac_f16**<br>
Multiply two packed half-precision float inputs component-wise and accumulate the result into the destination register using fused multiply add.

<a id="amdgpu_synid_gfx950_op_v_pk_fmac_f16_dpp"></a>

**v_pk_fmac_f16_dpp**<br>
See v_pk_fmac_f16.

<a id="amdgpu_synid_gfx950_op_v_sub_co_u32"></a>

**v_sub_co_u32**<br>
Subtract the second unsigned 32-bit integer input from the first input, store the result into a vector register and store the carry-out mask into a scalar register.

<a id="amdgpu_synid_gfx950_op_v_sub_co_u32_dpp"></a>

**v_sub_co_u32_dpp**<br>
See v_sub_co_u32.

<a id="amdgpu_synid_gfx950_op_v_sub_co_u32_sdwa"></a>

**v_sub_co_u32_sdwa**<br>
See v_sub_co_u32.

<a id="amdgpu_synid_gfx950_op_v_sub_f16"></a>

**v_sub_f16**<br>
Subtract the second floating point input from the first input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sub_f16_dpp"></a>

**v_sub_f16_dpp**<br>
See v_sub_f16.

<a id="amdgpu_synid_gfx950_op_v_sub_f16_sdwa"></a>

**v_sub_f16_sdwa**<br>
See v_sub_f16.

<a id="amdgpu_synid_gfx950_op_v_sub_f32"></a>

**v_sub_f32**<br>
Subtract the second floating point input from the first input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sub_f32_dpp"></a>

**v_sub_f32_dpp**<br>
See v_sub_f32.

<a id="amdgpu_synid_gfx950_op_v_sub_f32_sdwa"></a>

**v_sub_f32_sdwa**<br>
See v_sub_f32.

<a id="amdgpu_synid_gfx950_op_v_sub_u16"></a>

**v_sub_u16**<br>
Subtract the second unsigned 16-bit integer input from the first input and store the result into a vector register. No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_sub_u16_dpp"></a>

**v_sub_u16_dpp**<br>
See v_sub_u16.

<a id="amdgpu_synid_gfx950_op_v_sub_u16_sdwa"></a>

**v_sub_u16_sdwa**<br>
See v_sub_u16.

<a id="amdgpu_synid_gfx950_op_v_sub_u32"></a>

**v_sub_u32**<br>
Subtract the second unsigned 32-bit integer input from the first input and store the result into a vector register. No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_sub_u32_dpp"></a>

**v_sub_u32_dpp**<br>
See v_sub_u32.

<a id="amdgpu_synid_gfx950_op_v_sub_u32_sdwa"></a>

**v_sub_u32_sdwa**<br>
See v_sub_u32.

<a id="amdgpu_synid_gfx950_op_v_subb_co_u32"></a>

**v_subb_co_u32**<br>
Subtract the second unsigned 32-bit integer input from the first input, subtract a bit from the carry-in mask, store the result into a vector register and store the carry-out mask into a scalar register.

<a id="amdgpu_synid_gfx950_op_v_subb_co_u32_dpp"></a>

**v_subb_co_u32_dpp**<br>
See v_subb_co_u32.

<a id="amdgpu_synid_gfx950_op_v_subb_co_u32_sdwa"></a>

**v_subb_co_u32_sdwa**<br>
See v_subb_co_u32.

<a id="amdgpu_synid_gfx950_op_v_subbrev_co_u32"></a>

**v_subbrev_co_u32**<br>
Subtract the <i>first</i> unsigned 32-bit integer input from the <i>second</i> input, subtract a bit from the carry-in mask, store the result into a vector register and store the carry-out mask into a scalar register.

<a id="amdgpu_synid_gfx950_op_v_subbrev_co_u32_dpp"></a>

**v_subbrev_co_u32_dpp**<br>
See v_subbrev_co_u32.

<a id="amdgpu_synid_gfx950_op_v_subbrev_co_u32_sdwa"></a>

**v_subbrev_co_u32_sdwa**<br>
See v_subbrev_co_u32.

<a id="amdgpu_synid_gfx950_op_v_subrev_co_u32"></a>

**v_subrev_co_u32**<br>
Subtract the <i>first</i> unsigned 32-bit integer input from the <i>second</i> input, store the result into a vector register and store the carry-out mask into a scalar register.

<a id="amdgpu_synid_gfx950_op_v_subrev_co_u32_dpp"></a>

**v_subrev_co_u32_dpp**<br>
See v_subrev_co_u32.

<a id="amdgpu_synid_gfx950_op_v_subrev_co_u32_sdwa"></a>

**v_subrev_co_u32_sdwa**<br>
See v_subrev_co_u32.

<a id="amdgpu_synid_gfx950_op_v_subrev_f16"></a>

**v_subrev_f16**<br>
Subtract the <i>first</i> floating point input from the <i>second</i> input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_subrev_f16_dpp"></a>

**v_subrev_f16_dpp**<br>
See v_subrev_f16.

<a id="amdgpu_synid_gfx950_op_v_subrev_f16_sdwa"></a>

**v_subrev_f16_sdwa**<br>
See v_subrev_f16.

<a id="amdgpu_synid_gfx950_op_v_subrev_f32"></a>

**v_subrev_f32**<br>
Subtract the <i>first</i> floating point input from the <i>second</i> input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_subrev_f32_dpp"></a>

**v_subrev_f32_dpp**<br>
See v_subrev_f32.

<a id="amdgpu_synid_gfx950_op_v_subrev_f32_sdwa"></a>

**v_subrev_f32_sdwa**<br>
See v_subrev_f32.

<a id="amdgpu_synid_gfx950_op_v_subrev_u16"></a>

**v_subrev_u16**<br>
Subtract the <i>first</i> unsigned 16-bit integer input from the <i>second</i> input and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_subrev_u16_dpp"></a>

**v_subrev_u16_dpp**<br>
See v_subrev_u16.

<a id="amdgpu_synid_gfx950_op_v_subrev_u16_sdwa"></a>

**v_subrev_u16_sdwa**<br>
See v_subrev_u16.

<a id="amdgpu_synid_gfx950_op_v_subrev_u32"></a>

**v_subrev_u32**<br>
Subtract the <i>first</i> unsigned 32-bit integer input from the <i>second</i> input and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_subrev_u32_dpp"></a>

**v_subrev_u32_dpp**<br>
See v_subrev_u32.

<a id="amdgpu_synid_gfx950_op_v_subrev_u32_sdwa"></a>

**v_subrev_u32_sdwa**<br>
See v_subrev_u32.

<a id="amdgpu_synid_gfx950_op_v_xnor_b32"></a>

**v_xnor_b32**<br>
Calculate bitwise XNOR on two vector inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_xnor_b32_dpp"></a>

**v_xnor_b32_dpp**<br>
See v_xnor_b32.

<a id="amdgpu_synid_gfx950_op_v_xnor_b32_sdwa"></a>

**v_xnor_b32_sdwa**<br>
See v_xnor_b32.

<a id="amdgpu_synid_gfx950_op_v_xor_b32"></a>

**v_xor_b32**<br>
Calculate bitwise XOR on two vector inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_xor_b32_dpp"></a>

**v_xor_b32_dpp**<br>
See v_xor_b32.

<a id="amdgpu_synid_gfx950_op_v_xor_b32_sdwa"></a>

**v_xor_b32_sdwa**<br>
See v_xor_b32.

## VOP3

<a id="amdgpu_synid_gfx950_op_v_add3_u32"></a>

**v_add3_u32**<br>
Add three unsigned inputs and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_add_f64"></a>

**v_add_f64**<br>
Add two floating point inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_add_i16"></a>

**v_add_i16**<br>
Add two signed 16-bit integer inputs and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_add_i32"></a>

**v_add_i32**<br>
Add two signed 32-bit integer inputs and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_add_lshl_u32"></a>

**v_add_lshl_u32**<br>
Add the first two integer inputs, then given a shift count in the third input, calculate the logical shift left of the intermediate result, then store the final result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_alignbit_b32"></a>

**v_alignbit_b32**<br>
Align a 64-bit value encoded in the first two inputs to a bit position specified in the third input, then store the result into a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_v_alignbyte_b32"></a>

**v_alignbyte_b32**<br>
Align a 64-bit value encoded in the first two inputs to a byte position specified in the third input, then store the result into a 32-bit vector register.

<a id="amdgpu_synid_gfx950_op_v_and_or_b32"></a>

**v_and_or_b32**<br>
Calculate bitwise AND on the first two vector inputs, then compute the bitwise OR of the intermediate result and the third vector input, then store the final result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ashr_pk_i8_i32"></a>

**v_ashr_pk_i8_i32**<br>
Given two <i>signed</i> 32-bit integers and a shift count, calculate the arithmetic shift right (preserving sign bit) of the two integers, saturate the two results in the signed 8-bit interval [-128, 127], pack the bytes and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ashr_pk_u8_i32"></a>

**v_ashr_pk_u8_i32**<br>
Given two <i>signed</i> 32-bit integers and a shift count, calculate the arithmetic shift right (preserving sign bit) of the two integers, saturate the two results in the unsigned 8-bit interval [0, 255], pack the bytes and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ashrrev_i64"></a>

**v_ashrrev_i64**<br>
Given a shift count in the <i>first</i> vector input, calculate the arithmetic shift right (preserving sign bit) of the <i>second</i> vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_bcnt_u32_b32"></a>

**v_bcnt_u32_b32**<br>
Count the number of "1" bits in the vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_bfe_i32"></a>

**v_bfe_i32**<br>
Extract a signed bitfield from the first input using field offset from the second input and size from the third input, then store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_bfe_u32"></a>

**v_bfe_u32**<br>
Extract an unsigned bitfield from the first input using field offset from the second input and size from the third input, then store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_bfi_b32"></a>

**v_bfi_b32**<br>
Overwrite a bitfield in the third input with a bitfield from the second input using a mask from the first input, then store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_bfm_b32"></a>

**v_bfm_b32**<br>
Calculate a bitfield mask given a field offset and size and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_bitop3_b16"></a>

**v_bitop3_b16**<br>
Calculate the generic bitwise operation of three 16-bit vector inputs using a truth table encoded in the instruction and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_bitop3_b32"></a>

**v_bitop3_b32**<br>
Calculate the generic bitwise operation of three 32-bit vector inputs using a truth table encoded in the instruction and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cubeid_f32"></a>

**v_cubeid_f32**<br>
Compute the cubemap face ID of a 3D coordinate specified as three single-precision float inputs.  Store the result in <i>single-precision float</i> format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cubema_f32"></a>

**v_cubema_f32**<br>
Compute the cubemap major axis of a 3D coordinate specified as three single-precision float inputs.  Store the result in <i>single-precision float</i> format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cubesc_f32"></a>

**v_cubesc_f32**<br>
Compute the cubemap S coordinate of a 3D coordinate specified as three single-precision float inputs.  Store the result in <i>single-precision float</i> format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cubetc_f32"></a>

**v_cubetc_f32**<br>
Compute the cubemap T coordinate of a 3D coordinate specified as three single-precision float inputs.  Store the result in <i>single-precision float</i> format into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_bf16_f32"></a>

**v_cvt_pk_bf16_f32**<br>
Convert from two single-precision float inputs to a packed BF16 value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_bf8_f32"></a>

**v_cvt_pk_bf8_f32**<br>
Convert from two single-precision float inputs to a packed BF8 float value with round to nearest even semantics and store the result into 16 bits of a vector register using OPSEL.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_f16_f32"></a>

**v_cvt_pk_f16_f32**<br>
Convert from two single-precision float inputs to a packed half-precision value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_fp8_f32"></a>

**v_cvt_pk_fp8_f32**<br>
Convert from two single-precision float inputs to a packed FP8 float value with round to nearest even semantics and store the result into 16 bits of a vector register using OPSEL.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_i16_i32"></a>

**v_cvt_pk_i16_i32**<br>
Convert from two signed 32-bit integer inputs to a packed signed 16-bit integer value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_u16_u32"></a>

**v_cvt_pk_u16_u32**<br>
Convert from two unsigned 32-bit integer inputs to a packed unsigned 16-bit integer value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pk_u8_f32"></a>

**v_cvt_pk_u8_f32**<br>
Convert a single-precision float value from the first input to an unsigned 8-bit integer value and pack the result into one byte of the third input using the second input as a byte select.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pkaccum_u8_f32"></a>

**v_cvt_pkaccum_u8_f32**<br>
Convert a single-precision float value in the first input to an unsigned 8-bit integer value and store the result into one byte of the destination register using the second input as a byte select.

<a id="amdgpu_synid_gfx950_op_v_cvt_pknorm_i16_f16"></a>

**v_cvt_pknorm_i16_f16**<br>
Convert from two half-precision float inputs to a packed signed normalized short and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pknorm_i16_f32"></a>

**v_cvt_pknorm_i16_f32**<br>
Convert from two single-precision float inputs to a packed signed normalized short and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pknorm_u16_f16"></a>

**v_cvt_pknorm_u16_f16**<br>
Convert from two half-precision float inputs to a packed unsigned normalized short and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pknorm_u16_f32"></a>

**v_cvt_pknorm_u16_f32**<br>
Convert from two single-precision float inputs to a packed unsigned normalized short and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_pkrtz_f16_f32"></a>

**v_cvt_pkrtz_f16_f32**<br>
Convert two single-precision float inputs to a packed half-precision float value using round toward zero semantics (ignore the current rounding mode), and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_2xpk16_bf6_f32"></a>

**v_cvt_scalef32_2xpk16_bf6_f32**<br>
Scale packed 16-component single-precision float vectors from two source inputs using the exponent provided by the third single-precision float input, then convert the values to a packed 32-component BF6 float value.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_2xpk16_fp6_f32"></a>

**v_cvt_scalef32_2xpk16_fp6_f32**<br>
Scale packed 16-component single-precision float vectors from two source inputs using the exponent provided by the third single-precision float input, then convert the values to a packed 32-component FP6 float value.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_f16_bf8"></a>

**v_cvt_scalef32_f16_bf8**<br>
Convert from a BF8 float input to a half-precision float value, then scale the value using the exponent provided by the second single-precision float input. Store the result into a vector register. The value to convert is loaded from 8 bits of the input using OPSEL[1:0] to determine which byte to read.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_f16_fp8"></a>

**v_cvt_scalef32_f16_fp8**<br>
Convert from an FP8 float input to a half-precision float value, then scale the value using the exponent provided by the second single-precision float input. Store the result into a vector register. The value to convert is loaded from 8 bits of the input using OPSEL[1:0] to determine which byte to read.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_f32_bf8"></a>

**v_cvt_scalef32_f32_bf8**<br>
Convert from a BF8 float input to a single-precision float value, then scale the value using the exponent provided by the second single-precision float input. Store the result into a vector register. The value to convert is loaded from 8 bits of the input using OPSEL[1:0] to determine which byte to read.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_f32_fp8"></a>

**v_cvt_scalef32_f32_fp8**<br>
Convert from an FP8 float input to a single-precision float value, then scale the value using the exponent provided by the second single-precision float input. Store the result into a vector register. The value to convert is loaded from 8 bits of the input using OPSEL[1:0] to determine which byte to read.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_bf16_bf6"></a>

**v_cvt_scalef32_pk32_bf16_bf6**<br>
Convert from a packed 32-component BF6 float input to a packed BF16 float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_bf16_fp6"></a>

**v_cvt_scalef32_pk32_bf16_fp6**<br>
Convert from a packed 32-component FP6 float input to a packed BF16 float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_bf6_bf16"></a>

**v_cvt_scalef32_pk32_bf6_bf16**<br>
Scale a packed 32-component BF16 float input using the exponent provided by the second single-precision float input, then convert the values to a packed 32-component BF6 float value.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_bf6_f16"></a>

**v_cvt_scalef32_pk32_bf6_f16**<br>
Scale a packed 32-component half-precision float input using the exponent provided by the second single-precision float input, then convert the values to a packed 32-component BF6 float value.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_f16_bf6"></a>

**v_cvt_scalef32_pk32_f16_bf6**<br>
Convert from a packed 32-component BF6 float input to a packed half-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_f16_fp6"></a>

**v_cvt_scalef32_pk32_f16_fp6**<br>
Convert from a packed 32-component FP6 float input to a packed half-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_f32_bf6"></a>

**v_cvt_scalef32_pk32_f32_bf6**<br>
Convert from a packed 32-component BF6 float input to a packed single-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_f32_fp6"></a>

**v_cvt_scalef32_pk32_f32_fp6**<br>
Convert from a packed 32-component FP6 float input to a packed single-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_fp6_bf16"></a>

**v_cvt_scalef32_pk32_fp6_bf16**<br>
Scale a packed 32-component BF16 float input using the exponent provided by the second single-precision float input, then convert the values to a packed 32-component FP6 float value.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk32_fp6_f16"></a>

**v_cvt_scalef32_pk32_fp6_f16**<br>
Scale a packed 32-component half-precision float input using the exponent provided by the second single-precision float input, then convert the values to a packed 32-component FP6 float value.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_bf16_bf8"></a>

**v_cvt_scalef32_pk_bf16_bf8**<br>
Convert from a packed 2-component BF8 float input to a packed BF16 float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_bf16_fp4"></a>

**v_cvt_scalef32_pk_bf16_fp4**<br>
Convert from a packed 2-component FP4 float input to a packed BF16 float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register. The value to convert is loaded from 8 bits of the input using OPSEL[1:0] to determine which byte to read.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_bf16_fp8"></a>

**v_cvt_scalef32_pk_bf16_fp8**<br>
Convert from a packed 2-component FP8 float input to a packed BF16 float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_bf8_bf16"></a>

**v_cvt_scalef32_pk_bf8_bf16**<br>
Scale a packed 2-component BF16 float input using the exponent provided by the second single-precision float input, then convert the values to a packed BF8 float value with round toward nearest even semantics. Store the result into 16 bits of a vector register using OPSEL.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_bf8_f16"></a>

**v_cvt_scalef32_pk_bf8_f16**<br>
Scale a packed 2-component half-precision float input using the exponent provided by the second single-precision float input, then convert the values to a packed BF8 float value with round toward nearest even semantics. Store the result into 16 bits of a vector register using OPSEL.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_bf8_f32"></a>

**v_cvt_scalef32_pk_bf8_f32**<br>
Scale two single-precision float inputs using the exponent provided by the third single-precision float input, then convert the values to a packed BF8 float value with round toward nearest even semantics. Store the result into 16 bits of a vector register using OPSEL.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_f16_bf8"></a>

**v_cvt_scalef32_pk_f16_bf8**<br>
Convert from a packed 2-component BF8 float input to a packed half-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_f16_fp4"></a>

**v_cvt_scalef32_pk_f16_fp4**<br>
Convert from a packed 2-component FP4 float input to a packed half-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register. The value to convert is loaded from 8 bits of the input using OPSEL[1:0] to determine which byte to read.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_f16_fp8"></a>

**v_cvt_scalef32_pk_f16_fp8**<br>
Convert from a packed 2-component FP8 float input to a packed half-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_f32_bf8"></a>

**v_cvt_scalef32_pk_f32_bf8**<br>
Convert from a packed 2-component BF8 float input to a packed single-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_f32_fp4"></a>

**v_cvt_scalef32_pk_f32_fp4**<br>
Convert from a packed 2-component FP4 float input to a packed single-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register. The value to convert is loaded from 8 bits of the input using OPSEL[1:0] to determine which byte to read.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_f32_fp8"></a>

**v_cvt_scalef32_pk_f32_fp8**<br>
Convert from a packed 2-component FP8 float input to a packed single-precision float value, then scale the packed values using the exponent provided by the second single-precision float input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_fp4_bf16"></a>

**v_cvt_scalef32_pk_fp4_bf16**<br>
Scale a packed 2-component BF16 float input using the exponent provided by the second single-precision float input, then convert the values to a packed FP4 float value with round toward nearest even semantics. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_fp4_f16"></a>

**v_cvt_scalef32_pk_fp4_f16**<br>
Scale a packed 2-component half-precision float input using the exponent provided by the second single-precision float input, then convert the values to a packed FP4 float value with round toward nearest even semantics. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_fp4_f32"></a>

**v_cvt_scalef32_pk_fp4_f32**<br>
Scale two single-precision float inputs using the exponent provided by the third single-precision float input, then convert the values to a packed FP4 float value with round toward nearest even semantics. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_fp8_bf16"></a>

**v_cvt_scalef32_pk_fp8_bf16**<br>
Scale a packed 2-component BF16 float input using the exponent provided by the second single-precision float input, then convert the values to a packed FP8 float value with round toward nearest even semantics. Store the result into 16 bits of a vector register using OPSEL.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_fp8_f16"></a>

**v_cvt_scalef32_pk_fp8_f16**<br>
Scale a packed 2-component half-precision float input using the exponent provided by the second single-precision float input, then convert the values to a packed FP8 float value with round toward nearest even semantics. Store the result into 16 bits of a vector register using OPSEL.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_pk_fp8_f32"></a>

**v_cvt_scalef32_pk_fp8_f32**<br>
Scale two single-precision float inputs using the exponent provided by the third single-precision float input, then convert the values to a packed FP8 float value with round toward nearest even semantics. Store the result into 16 bits of a vector register using OPSEL.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_bf8_bf16"></a>

**v_cvt_scalef32_sr_bf8_bf16**<br>
Scale a BF16 float input using the exponent provided by the third single-precision float input, then convert the values to a BF8 float value with stochastic rounding using seed data from the second input. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_bf8_f16"></a>

**v_cvt_scalef32_sr_bf8_f16**<br>
Scale a half-precision float input using the exponent provided by the third single-precision float input, then convert the values to a BF8 float value with stochastic rounding using seed data from the second input. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_bf8_f32"></a>

**v_cvt_scalef32_sr_bf8_f32**<br>
Scale a single-precision float input using the exponent provided by the third single-precision float input, then convert the values to a BF8 float value with stochastic rounding using seed data from the second input. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_fp8_bf16"></a>

**v_cvt_scalef32_sr_fp8_bf16**<br>
Scale a BF16 float input using the exponent provided by the third single-precision float input, then convert the values to an FP8 float value with stochastic rounding using seed data from the second input. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_fp8_f16"></a>

**v_cvt_scalef32_sr_fp8_f16**<br>
Scale a half-precision float input using the exponent provided by the third single-precision float input, then convert the values to an FP8 float value with stochastic rounding using seed data from the second input. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_fp8_f32"></a>

**v_cvt_scalef32_sr_fp8_f32**<br>
Scale a single-precision float input using the exponent provided by the third single-precision float input, then convert the values to an FP8 float value with stochastic rounding using seed data from the second input. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_pk32_bf6_bf16"></a>

**v_cvt_scalef32_sr_pk32_bf6_bf16**<br>
Scale a packed 32-component BF16 float input using the exponent provided by the third single-precision float input, then convert the values to a packed 32-component BF6 float value with stochastic rounding using seed data from the second input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_pk32_bf6_f16"></a>

**v_cvt_scalef32_sr_pk32_bf6_f16**<br>
Scale a packed 32-component half-precision float input using the exponent provided by the third single-precision float input, then convert the values to a packed 32-component BF6 float value with stochastic rounding using seed data from the second input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_pk32_bf6_f32"></a>

**v_cvt_scalef32_sr_pk32_bf6_f32**<br>
Scale a packed 32-component single-precision float input using the exponent provided by the third single-precision float input, then convert the values to a packed 32-component BF6 float value with stochastic rounding using seed data from the second input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_pk32_fp6_bf16"></a>

**v_cvt_scalef32_sr_pk32_fp6_bf16**<br>
Scale a packed 32-component BF16 float input using the exponent provided by the third single-precision float input, then convert the values to a packed 32-component FP6 float value with stochastic rounding using seed data from the second input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_pk32_fp6_f16"></a>

**v_cvt_scalef32_sr_pk32_fp6_f16**<br>
Scale a packed 32-component half-precision float input using the exponent provided by the third single-precision float input, then convert the values to a packed 32-component FP6 float value with stochastic rounding using seed data from the second input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_pk32_fp6_f32"></a>

**v_cvt_scalef32_sr_pk32_fp6_f32**<br>
Scale a packed 32-component single-precision float input using the exponent provided by the third single-precision float input, then convert the values to a packed 32-component FP6 float value with stochastic rounding using seed data from the second input.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_pk_fp4_bf16"></a>

**v_cvt_scalef32_sr_pk_fp4_bf16**<br>
Scale a packed 2-component BF16 float input using the exponent provided by the third single-precision float input, then convert the values to a packed FP4 float value with stochastic rounding using seed data from the second input. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_pk_fp4_f16"></a>

**v_cvt_scalef32_sr_pk_fp4_f16**<br>
Scale a packed 2-component half-precision float input using the exponent provided by the third single-precision float input, then convert the values to a packed FP4 float value with stochastic rounding using seed data from the second input. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_scalef32_sr_pk_fp4_f32"></a>

**v_cvt_scalef32_sr_pk_fp4_f32**<br>
Scale a packed 2-component single-precision float input using the exponent provided by the third single-precision float input, then convert the values to a packed FP4 float value with stochastic rounding using seed data from the second input. Store the result into 8 bits of a vector register using OPSEL[3:2] to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_sr_bf16_f32"></a>

**v_cvt_sr_bf16_f32**<br>
Convert from a single-precision float input to a BF16 value with stochastic rounding using seed data from the second input.  Store the result into 16 bits of a vector register using OPSEL to determine which word of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_sr_bf8_f32"></a>

**v_cvt_sr_bf8_f32**<br>
Convert from a single-precision float input to a BF8 value with stochastic rounding using seed data from the second input.  Store the result into 8 bits of a vector register using OPSEL to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_sr_f16_f32"></a>

**v_cvt_sr_f16_f32**<br>
Convert from a single-precision float input to a half-precision value with stochastic rounding using seed data from the second input.  Store the result into 16 bits of a vector register using OPSEL to determine which word of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_cvt_sr_fp8_f32"></a>

**v_cvt_sr_fp8_f32**<br>
Convert from a single-precision float input to an FP8 value with stochastic rounding using seed data from the second input.  Store the result into 8 bits of a vector register using OPSEL to determine which byte of the destination to overwrite.

<a id="amdgpu_synid_gfx950_op_v_div_fixup_f16"></a>

**v_div_fixup_f16**<br>
Given a half-precision float quotient in the first input, a denominator in the second input and a numerator in the third input, detect and apply corner cases related to division, including divide by zero, NaN inputs and overflow, and modify the quotient accordingly.  Generate any invalid, denormal and divide-by-zero exceptions that are a result of the division.  Store the modified quotient into a vector register.  This operation handles corner cases in a division macro such as divide by zero and NaN inputs.  This operation is well defined when the quotient is approximately equal to the numerator divided by the denominator.  Other inputs produce a predictable result but may not be mathematically useful.

<a id="amdgpu_synid_gfx950_op_v_div_fixup_f32"></a>

**v_div_fixup_f32**<br>
Given a single-precision float quotient in the first input, a denominator in the second input and a numerator in the third input, detect and apply corner cases related to division, including divide by zero, NaN inputs and overflow, and modify the quotient accordingly.  Generate any invalid, denormal and divide-by-zero exceptions that are a result of the division.  Store the modified quotient into a vector register.  This operation handles corner cases in a division macro such as divide by zero and NaN inputs.  This operation is well defined when the quotient is approximately equal to the numerator divided by the denominator.  Other inputs produce a predictable result but may not be mathematically useful.

<a id="amdgpu_synid_gfx950_op_v_div_fixup_f64"></a>

**v_div_fixup_f64**<br>
Given a double-precision float quotient in the first input, a denominator in the second input and a numerator in the third input, detect and apply corner cases related to division, including divide by zero, NaN inputs and overflow, and modify the quotient accordingly.  Generate any invalid, denormal and divide-by-zero exceptions that are a result of the division.  Store the modified quotient into a vector register.  This operation handles corner cases in a division macro such as divide by zero and NaN inputs.  This operation is well defined when the quotient is approximately equal to the numerator divided by the denominator.  Other inputs produce a predictable result but may not be mathematically useful.

<a id="amdgpu_synid_gfx950_op_v_div_fixup_legacy_f16"></a>

**v_div_fixup_legacy_f16**<br>
Half precision division fixup. Has non-standard rule for OPSEL.\fS0 = Quotient, S1 = Denominator, S2 = Numerator.\fGiven a numerator, denominator, and quotient from a divide, this opcode detects and applies specific case numerics, touching up the quotient if necessary.  This opcode also generates invalid, denorm and divide by zero exceptions caused by the division.

<a id="amdgpu_synid_gfx950_op_v_div_fmas_f32"></a>

**v_div_fmas_f32**<br>
Multiply two single-precision float inputs and add a third input using fused multiply add, then scale the exponent of the result by a fixed factor if the vector condition code is set.  Store the result into a vector register.  This operation is designed for use in floating point division macros and relies on V_DIV_SCALE_F32 to set the vector condition code iff the quotient requires post-scaling.

<a id="amdgpu_synid_gfx950_op_v_div_fmas_f64"></a>

**v_div_fmas_f64**<br>
Multiply two double-precision float inputs and add a third input using fused multiply add, then scale the exponent of the result by a fixed factor if the vector condition code is set.  Store the result into a vector register.  This operation is designed for use in floating point division macros and relies on V_DIV_SCALE_F64 to set the vector condition code iff the quotient requires post-scaling.

<a id="amdgpu_synid_gfx950_op_v_div_scale_f32"></a>

**v_div_scale_f32**<br>
Given a single-precision float value to scale in the first input, a denominator in the second input and a numerator in the third input, scale the first input for division if required to avoid subnormal terms appearing during application of the Newton-Raphson correction method.  Store the scaled result into a vector register and set the vector condition code iff post-scaling is required.  This operation is designed for use in a high precision division macro.  The first input should be the same value as either the second or third input; other scale values produce predictable results but may not be mathematically useful. The vector condition code is used by V_DIV_FMAS_F32 to determine if the quotient requires post-scaling.

<a id="amdgpu_synid_gfx950_op_v_div_scale_f64"></a>

**v_div_scale_f64**<br>
Given a double-precision float value to scale in the first input, a denominator in the second input and a numerator in the third input, scale the first input for division if required to avoid subnormal terms appearing during application of the Newton-Raphson correction method.  Store the scaled result into a vector register and set the vector condition code iff post-scaling is required.  This operation is designed for use in a high precision division macro.  The first input should be the same value as either the second or third input; other scale values produce predictable results but may not be mathematically useful. The vector condition code is used by V_DIV_FMAS_F64 to determine if the quotient requires post-scaling.

<a id="amdgpu_synid_gfx950_op_v_fma_f16"></a>

**v_fma_f16**<br>
Multiply two half-precision float inputs and add a third input using fused multiply add, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_fma_f32"></a>

**v_fma_f32**<br>
Multiply two single-precision float inputs and add a third input using fused multiply add, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_fma_f64"></a>

**v_fma_f64**<br>
Multiply two double-precision float inputs and add a third input using fused multiply add, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_fma_legacy_f16"></a>

**v_fma_legacy_f16**<br>
Fused half precision multiply add.  Implements IEEE rules and non-standard rule for OPSEL.

<a id="amdgpu_synid_gfx950_op_v_ldexp_f32"></a>

**v_ldexp_f32**<br>
Multiply the first input, a floating point value, by an integral power of 2 specified in the second input, a signed integer value, and store the floating point result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_ldexp_f64"></a>

**v_ldexp_f64**<br>
Multiply the first input, a floating point value, by an integral power of 2 specified in the second input, a signed integer value, and store the floating point result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_lerp_u8"></a>

**v_lerp_u8**<br>
Average two 4-D vectors stored as packed bytes in the first two inputs with rounding control provided by the third input, then store the result into a vector register. Each byte in the third input acts as a rounding mode for the corresponding element; if the LSB is set then 0.5 rounds up, otherwise 0.5 truncates.

<a id="amdgpu_synid_gfx950_op_v_lshl_add_u32"></a>

**v_lshl_add_u32**<br>
Given a shift count in the second input, calculate the logical shift left of the first input, then add the third input to the intermediate result, then store the final result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_lshl_add_u64"></a>

**v_lshl_add_u64**<br>
Given a shift count in the second input, calculate the logical shift left of the first input, then add the third input to the intermediate result, then store the final result into a vector register.  For this opcode the shift count must be between 0 and 4, higher shift counts are unsupported.

<a id="amdgpu_synid_gfx950_op_v_lshl_or_b32"></a>

**v_lshl_or_b32**<br>
Given a shift count in the second input, calculate the logical shift left of the first input, then calculate the bitwise OR of the intermediate result and the third input, then store the final result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_lshlrev_b64"></a>

**v_lshlrev_b64**<br>
Given a shift count in the <i>first</i> vector input, calculate the logical shift left of the <i>second</i> vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_lshrrev_b64"></a>

**v_lshrrev_b64**<br>
Given a shift count in the <i>first</i> vector input, calculate the logical shift right of the <i>second</i> vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mad_f16"></a>

**v_mad_f16**<br>
Multiply two half-precision float inputs and add a third input, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mad_i16"></a>

**v_mad_i16**<br>
Multiply two signed 16-bit integer inputs, add a signed 16-bit integer value from a third input, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mad_i32_i16"></a>

**v_mad_i32_i16**<br>
Multiply two signed 16-bit integer inputs in the signed 32-bit integer domain, add a signed 32-bit integer value from a third input, and store the result as a signed 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mad_i32_i24"></a>

**v_mad_i32_i24**<br>
Multiply two signed 24-bit integer inputs in the signed 32-bit integer domain, add a signed 32-bit integer value from a third input, and store the result as a signed 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mad_i64_i32"></a>

**v_mad_i64_i32**<br>
Multiply two signed integer inputs, add a third signed integer input, store the result into a 64-bit vector register and store the overflow/carryout into a scalar mask register.

<a id="amdgpu_synid_gfx950_op_v_mad_legacy_f16"></a>

**v_mad_legacy_f16**<br>
Multiply add of FP16 values.  Implements IEEE rules and non-standard rule for OPSEL.

<a id="amdgpu_synid_gfx950_op_v_mad_legacy_i16"></a>

**v_mad_legacy_i16**<br>
Multiply add of signed short values.  Has non-standard rule for OPSEL.

<a id="amdgpu_synid_gfx950_op_v_mad_legacy_u16"></a>

**v_mad_legacy_u16**<br>
Multiply add of unsigned short values.  Has non-standard rule for OPSEL.

<a id="amdgpu_synid_gfx950_op_v_mad_u16"></a>

**v_mad_u16**<br>
Multiply two unsigned 16-bit integer inputs, add an unsigned 16-bit integer value from a third input, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mad_u32_u16"></a>

**v_mad_u32_u16**<br>
Multiply two unsigned 16-bit integer inputs in the unsigned 32-bit integer domain, add an unsigned 32-bit integer value from a third input, and store the result as an unsigned 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mad_u32_u24"></a>

**v_mad_u32_u24**<br>
Multiply two unsigned 24-bit integer inputs in the unsigned 32-bit integer domain, add a unsigned 32-bit integer value from a third input, and store the result as an unsigned 32-bit integer into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mad_u64_u32"></a>

**v_mad_u64_u32**<br>
Multiply two unsigned integer inputs, add a third unsigned integer input, store the result into a 64-bit vector register and store the overflow/carryout into a scalar mask register.

<a id="amdgpu_synid_gfx950_op_v_max3_f16"></a>

**v_max3_f16**<br>
Select the maximum of three half-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max3_f32"></a>

**v_max3_f32**<br>
Select the maximum of three single-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max3_i16"></a>

**v_max3_i16**<br>
Select the maximum of three signed 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max3_i32"></a>

**v_max3_i32**<br>
Select the maximum of three signed 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max3_u16"></a>

**v_max3_u16**<br>
Select the maximum of three unsigned 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max3_u32"></a>

**v_max3_u32**<br>
Select the maximum of three unsigned 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_max_f64"></a>

**v_max_f64**<br>
Select the maximum of two double-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_maximum3_f32"></a>

**v_maximum3_f32**<br>
Select the IEEE maximum() of three single-precision float inputs and store the result into a vector register.\fA signaling NaN in either argument is propagated to the result.

<a id="amdgpu_synid_gfx950_op_v_mbcnt_hi_u32_b32"></a>

**v_mbcnt_hi_u32_b32**<br>
For each lane 32 <= <i>N</i> < 64, examine the <i>N</i> least significant bits of the first input and count how many of those bits are "1".  For lane positions 0 <= <i>N</i> < 32 <i>no</i> bits are examined and the count is zero.  Add this count to the value in the second input and store the result into a vector register.  In conjunction with V_MBCNT_LO_U32_B32 and with a vector condition code as input, this counts the number of lanes at or below the current lane number that have set their vector condition code bit.

<a id="amdgpu_synid_gfx950_op_v_mbcnt_lo_u32_b32"></a>

**v_mbcnt_lo_u32_b32**<br>
For each lane 0 <= <i>N</i> < 32, examine the <i>N</i> least significant bits of the first input and count how many of those bits are "1".  For each lane 32 <= <i>N</i> < 64, all "1" bits in the first input are counted.  Add this count to the value in the second input and store the result into a vector register.  In conjunction with V_MBCNT_HI_U32_B32 and with a vector condition code as input, this counts the number of lanes at or below the current lane number that have set their vector condition code bit.

<a id="amdgpu_synid_gfx950_op_v_med3_f16"></a>

**v_med3_f16**<br>
Select the median of three half-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_med3_f32"></a>

**v_med3_f32**<br>
Select the median of three single-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_med3_i16"></a>

**v_med3_i16**<br>
Select the median of three signed 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_med3_i32"></a>

**v_med3_i32**<br>
Select the median of three signed 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_med3_u16"></a>

**v_med3_u16**<br>
Select the median of three unsigned 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_med3_u32"></a>

**v_med3_u32**<br>
Select the median of three unsigned 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min3_f16"></a>

**v_min3_f16**<br>
Select the minimum of three half-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min3_f32"></a>

**v_min3_f32**<br>
Select the minimum of three single-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min3_i16"></a>

**v_min3_i16**<br>
Select the minimum of three signed 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min3_i32"></a>

**v_min3_i32**<br>
Select the minimum of three signed 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min3_u16"></a>

**v_min3_u16**<br>
Select the minimum of three unsigned 16-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min3_u32"></a>

**v_min3_u32**<br>
Select the minimum of three unsigned 32-bit integer inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_min_f64"></a>

**v_min_f64**<br>
Select the minimum of two double-precision float inputs and store the selected value into a vector register.

<a id="amdgpu_synid_gfx950_op_v_minimum3_f32"></a>

**v_minimum3_f32**<br>
Select the IEEE minimum() of three single-precision float inputs and store the result into a vector register.\fA signaling NaN in either argument is propagated to the result.

<a id="amdgpu_synid_gfx950_op_v_mqsad_pk_u16_u8"></a>

**v_mqsad_pk_u16_u8**<br>
Perform the V_MSAD_U8 operation four times using different slices of the first array, all entries of the second array and each entry of the third array.  Truncate each result to 16 bits, pack the values into a 4-entry array and store the array into a vector register.  The first input is an 8-entry array of unsigned 8-bit integers, the second input is a 4-entry array of unsigned 8-bit integers and the third input is a 4-entry array of unsigned 16-bit integers.

<a id="amdgpu_synid_gfx950_op_v_mqsad_u32_u8"></a>

**v_mqsad_u32_u8**<br>
Perform the V_MSAD_U8 operation four times using different slices of the first array, all entries of the second array and each entry of the third array.  Pack each 32-bit value into a 4-entry array and store the array into a vector register.  The first input is an 8-entry array of unsigned 8-bit integers, the second input is a 4-entry array of unsigned 8-bit integers and the third input is a 4-entry array of unsigned 32-bit integers.

<a id="amdgpu_synid_gfx950_op_v_msad_u8"></a>

**v_msad_u8**<br>
Calculate the sum of absolute differences of elements in two packed 4-component unsigned 8-bit integer inputs, except that elements where the <i>second</i> input (known as the reference input) is zero are not included in the sum.  Add an unsigned 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_f64"></a>

**v_mul_f64**<br>
Multiply two floating point inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_hi_i32"></a>

**v_mul_hi_i32**<br>
Multiply two signed 32-bit integer inputs and store the high 32 bits of the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_hi_u32"></a>

**v_mul_hi_u32**<br>
Multiply two unsigned 32-bit integer inputs and store the high 32 bits of the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mul_legacy_f32"></a>

**v_mul_legacy_f32**<br>
Multiply two floating point inputs and store the result into a vector register. Follows DX9 rules where 0.0 times anything produces 0.0 (this differs from other APIs when the other input is infinity or NaN).

<a id="amdgpu_synid_gfx950_op_v_mul_lo_u32"></a>

**v_mul_lo_u32**<br>
Multiply two unsigned 32-bit integer inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_or3_b32"></a>

**v_or3_b32**<br>
Calculate the bitwise OR of three vector inputs and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pack_b32_f16"></a>

**v_pack_b32_f16**<br>
Pack two half-precision float values into a single 32-bit value and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_perm_b32"></a>

**v_perm_b32**<br>
Permute a 64-bit value constructed from two vector inputs (most significant bits come from the first input) using a per-lane selector from the third input.  The lane selector allows each byte of the result to choose from any of the 8 input bytes, perform sign extension or pad with 0/1 bits.  Store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_qsad_pk_u16_u8"></a>

**v_qsad_pk_u16_u8**<br>
Perform the V_SAD_U8 operation four times using different slices of the first array, all entries of the second array and each entry of the third array.  Truncate each result to 16 bits, pack the values into a 4-entry array and store the array into a vector register.  The first input is an 8-entry array of unsigned 8-bit integers, the second input is a 4-entry array of unsigned 8-bit integers and the third input is a 4-entry array of unsigned 16-bit integers.

<a id="amdgpu_synid_gfx950_op_v_readlane_b32"></a>

**v_readlane_b32**<br>
Read the scalar value in the specified lane of the first input where the lane select is in the second input.  Store the result into a scalar register.

<a id="amdgpu_synid_gfx950_op_v_sad_hi_u8"></a>

**v_sad_hi_u8**<br>
Calculate the sum of absolute differences of elements in two packed 4-component unsigned 8-bit integer inputs, shift the sum left by 16 bits, add an unsigned 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sad_u16"></a>

**v_sad_u16**<br>
Calculate the sum of absolute differences of elements in two packed 2-component unsigned 16-bit integer inputs, add an unsigned 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sad_u32"></a>

**v_sad_u32**<br>
Calculate the absolute difference of two unsigned 32-bit integer inputs, add an unsigned 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sad_u8"></a>

**v_sad_u8**<br>
Calculate the sum of absolute differences of elements in two packed 4-component unsigned 8-bit integer inputs, add an unsigned 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_sub_i16"></a>

**v_sub_i16**<br>
Subtract the second signed 16-bit integer input from the first input and store the result into a vector register. No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_sub_i32"></a>

**v_sub_i32**<br>
Subtract the second signed 32-bit integer input from the first input and store the result into a vector register. No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_trig_preop_f64"></a>

**v_trig_preop_f64**<br>
Look up a 53-bit segment of 2/PI using an integer segment select in the second input.  Scale the intermediate result by the exponent from the first double-precision float input and store the double-precision float result into a vector register.  This operation returns an aligned, double precision segment of 2/PI needed to do trigonometric argument reduction on the floating point input.  Multiple segments can be accessed using the first input.  Rounding is toward zero.  Large floating point inputs (with an exponent > 1968) are scaled to avoid loss of precision through denormalization.

<a id="amdgpu_synid_gfx950_op_v_writelane_b32"></a>

**v_writelane_b32**<br>
Write the scalar value in the first input into the specified lane of a vector register where the lane select is in the second input.

<a id="amdgpu_synid_gfx950_op_v_xad_u32"></a>

**v_xad_u32**<br>
Calculate bitwise XOR of the first two vector inputs, then add the third vector input to the intermediate result, then store the final result into a vector register.

## VOP3P

<a id="amdgpu_synid_gfx950_op_v_accvgpr_read"></a>

**v_accvgpr_read**<br>
Move 32 bits of data from an accumulator vector register into an architectural vector register.

<a id="amdgpu_synid_gfx950_op_v_accvgpr_write"></a>

**v_accvgpr_write**<br>
Move 32 bits of data from an architectural vector register into an accumulator vector register.

<a id="amdgpu_synid_gfx950_op_v_dot2_f32_bf16"></a>

**v_dot2_f32_bf16**<br>
Calculate the dot product of BF16 float 2-vectors from the first and second inputs, convert the product to single-precision float format, add the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_dot2_f32_f16"></a>

**v_dot2_f32_f16**<br>
Compute the dot product of two packed 2-D half-precision float inputs in the single-precision float domain, add a single-precision float value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_dot2_i32_i16"></a>

**v_dot2_i32_i16**<br>
Compute the dot product of two packed 2-D signed 16-bit integer inputs in the signed 32-bit integer domain, add a signed 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_dot2_u32_u16"></a>

**v_dot2_u32_u16**<br>
Compute the dot product of two packed 2-D unsigned 16-bit integer inputs in the unsigned 32-bit integer domain, add an unsigned 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_dot4_i32_i8"></a>

**v_dot4_i32_i8**<br>
Compute the dot product of two packed 4-D signed 8-bit integer inputs in the signed 32-bit integer domain, add a signed 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_dot4_u32_u8"></a>

**v_dot4_u32_u8**<br>
Compute the dot product of two packed 4-D unsigned 8-bit integer inputs in the unsigned 32-bit integer domain, add an unsigned 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_dot8_i32_i4"></a>

**v_dot8_i32_i4**<br>
Compute the dot product of two packed 8-D signed 4-bit integer inputs in the signed 32-bit integer domain, add a signed 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_dot8_u32_u4"></a>

**v_dot8_u32_u4**<br>
Compute the dot product of two packed 8-D unsigned 4-bit integer inputs in the unsigned 32-bit integer domain, add an unsigned 32-bit integer value from the third input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_mad_mix_f32"></a>

**v_mad_mix_f32**<br>
Multiply two inputs and add a third input where the inputs are a mix of half-precision float and single-precision float values.   Store the result into  a vector register.  Size and location of the three inputs are controlled by <tt>{ OPSEL_HI[i], OPSEL[i] }</tt>: <tt>0=src[31:0]</tt>, <tt>1=src[31:0]</tt>, <tt>2=src[15:0]</tt>, <tt>3=src[31:16]</tt>.  For MIX opcodes the NEG_HI instruction field acts as an absolute-value modifier for the three inputs.

<a id="amdgpu_synid_gfx950_op_v_mad_mixhi_f16"></a>

**v_mad_mixhi_f16**<br>
Multiply two inputs and add a third input where the inputs are a mix of half-precision float and single-precision float values.  Convert the result to a half-precision float. Store the result into the high bits of a vector register.  Size and location of the three inputs are controlled by <tt>{ OPSEL_HI[i], OPSEL[i] }</tt>: <tt>0=src[31:0]</tt>, <tt>1=src[31:0]</tt>, <tt>2=src[15:0]</tt>, <tt>3=src[31:16]</tt>.  For MIX opcodes the NEG_HI instruction field acts as an absolute-value modifier for the three inputs.

<a id="amdgpu_synid_gfx950_op_v_mad_mixlo_f16"></a>

**v_mad_mixlo_f16**<br>
Multiply two inputs and add a third input where the inputs are a mix of half-precision float and single-precision float values.  Convert the result to a half-precision float. Store the result into the low bits of a vector register.  Size and location of the three inputs are controlled by <tt>{ OPSEL_HI[i], OPSEL[i] }</tt>: <tt>0=src[31:0]</tt>, <tt>1=src[31:0]</tt>, <tt>2=src[15:0]</tt>, <tt>3=src[31:16]</tt>.  For MIX opcodes the NEG_HI instruction field acts as an absolute-value modifier for the three inputs.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x128_f8f6f4"></a>

**v_mfma_f32_16x16x128_f8f6f4**<br>
Multiply the 16x128 matrix in the first input by the 128x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x128) * B (128x16) + C (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A may be one of several small float formats determined by CBSZ.  Matrix B may be one of several small float formats determined by BLGP.  The formats are selected via the following table:@tabbing{16}0 \tFP8 E4M3\n1   \tFP8 E5M2\n2   \tFP6 E2M3\n3   \tFP6 E3M2\n4   \tFP4 E2M1\n@endtabbingMatrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x16_bf16"></a>

**v_mfma_f32_16x16x16_bf16**<br>
Multiply the 16x16 matrix in the first input by the 16x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x16) * B (16x16) + C (16x16) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are BF16 float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x16_f16"></a>

**v_mfma_f32_16x16x16_f16**<br>
Multiply the 16x16 matrix in the first input by the 16x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x16) * B (16x16) + C (16x16) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are half-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x1_4b_f32"></a>

**v_mfma_f32_16x16x1_4b_f32**<br>
Multiply the 16x1 matrix in the first input by the 1x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x1) * B (1x16) + C (16x16) @text  \fThis instruction performs 4 matrix multiplies.  Each operand contains 4 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are single-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x32_bf16"></a>

**v_mfma_f32_16x16x32_bf16**<br>
Multiply the 16x32 matrix in the first input by the 32x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x32) * B (32x16) + C (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrices A and B are BF16 float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x32_bf8_bf8"></a>

**v_mfma_f32_16x16x32_bf8_bf8**<br>
Multiply the 16x32 matrix in the first input by the 32x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x32) * B (32x16) + C (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is BF8 float format.  Matrix B is BF8 float format. Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x32_bf8_fp8"></a>

**v_mfma_f32_16x16x32_bf8_fp8**<br>
Multiply the 16x32 matrix in the first input by the 32x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x32) * B (32x16) + C (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is BF8 float format.  Matrix B is FP8 float format. Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x32_f16"></a>

**v_mfma_f32_16x16x32_f16**<br>
Multiply the 16x32 matrix in the first input by the 32x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x32) * B (32x16) + C (16x16) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are half-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x32_fp8_bf8"></a>

**v_mfma_f32_16x16x32_fp8_bf8**<br>
Multiply the 16x32 matrix in the first input by the 32x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x32) * B (32x16) + C (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is FP8 float format.  Matrix B is BF8 float format. Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x32_fp8_fp8"></a>

**v_mfma_f32_16x16x32_fp8_fp8**<br>
Multiply the 16x32 matrix in the first input by the 32x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x32) * B (32x16) + C (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is FP8 float format.  Matrix B is FP8 float format. Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x4_4b_bf16"></a>

**v_mfma_f32_16x16x4_4b_bf16**<br>
Multiply the 16x4 matrix in the first input by the 4x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x4) * B (4x16) + C (16x16) @text  \fThis instruction performs 4 matrix multiplies.  Each operand contains 4 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are BF16 float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x4_4b_f16"></a>

**v_mfma_f32_16x16x4_4b_f16**<br>
Multiply the 16x4 matrix in the first input by the 4x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x4) * B (4x16) + C (16x16) @text  \fThis instruction performs 4 matrix multiplies.  Each operand contains 4 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are half-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_16x16x4_f32"></a>

**v_mfma_f32_16x16x4_f32**<br>
Multiply the 16x4 matrix in the first input by the 4x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x4) * B (4x16) + C (16x16) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are single-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x16_bf16"></a>

**v_mfma_f32_32x32x16_bf16**<br>
Multiply the 32x16 matrix in the first input by the 16x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x16) * B (16x32) + C (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrices A and B are BF16 float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x16_bf8_bf8"></a>

**v_mfma_f32_32x32x16_bf8_bf8**<br>
Multiply the 32x16 matrix in the first input by the 16x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x16) * B (16x32) + C (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is BF8 float format.  Matrix B is BF8 float format. Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x16_bf8_fp8"></a>

**v_mfma_f32_32x32x16_bf8_fp8**<br>
Multiply the 32x16 matrix in the first input by the 16x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x16) * B (16x32) + C (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is BF8 float format.  Matrix B is FP8 float format. Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x16_f16"></a>

**v_mfma_f32_32x32x16_f16**<br>
Multiply the 32x16 matrix in the first input by the 16x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x16) * B (16x32) + C (32x32) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are half-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x16_fp8_bf8"></a>

**v_mfma_f32_32x32x16_fp8_bf8**<br>
Multiply the 32x16 matrix in the first input by the 16x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x16) * B (16x32) + C (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is FP8 float format.  Matrix B is BF8 float format. Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x16_fp8_fp8"></a>

**v_mfma_f32_32x32x16_fp8_fp8**<br>
Multiply the 32x16 matrix in the first input by the 16x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x16) * B (16x32) + C (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is FP8 float format.  Matrix B is FP8 float format. Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x1_2b_f32"></a>

**v_mfma_f32_32x32x1_2b_f32**<br>
Multiply the 32x1 matrix in the first input by the 1x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x1) * B (1x32) + C (32x32) @text  \fThis instruction performs 2 matrix multiplies.  Each operand contains 2 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are single-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x2_f32"></a>

**v_mfma_f32_32x32x2_f32**<br>
Multiply the 32x2 matrix in the first input by the 2x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x2) * B (2x32) + C (32x32) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are single-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x4_2b_bf16"></a>

**v_mfma_f32_32x32x4_2b_bf16**<br>
Multiply the 32x4 matrix in the first input by the 4x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x4) * B (4x32) + C (32x32) @text  \fThis instruction performs 2 matrix multiplies.  Each operand contains 2 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are BF16 float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x4_2b_f16"></a>

**v_mfma_f32_32x32x4_2b_f16**<br>
Multiply the 32x4 matrix in the first input by the 4x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x4) * B (4x32) + C (32x32) @text  \fThis instruction performs 2 matrix multiplies.  Each operand contains 2 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are half-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x64_f8f6f4"></a>

**v_mfma_f32_32x32x64_f8f6f4**<br>
Multiply the 32x64 matrix in the first input by the 64x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x64) * B (64x32) + C (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A may be one of several small float formats determined by CBSZ.  Matrix B may be one of several small float formats determined by BLGP.  The formats are selected via the following table:@tabbing{16}0 \tFP8 E4M3\n1   \tFP8 E5M2\n2   \tFP6 E2M3\n3   \tFP6 E3M2\n4   \tFP4 E2M1\n@endtabbingMatrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x8_bf16"></a>

**v_mfma_f32_32x32x8_bf16**<br>
Multiply the 32x8 matrix in the first input by the 8x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x8) * B (8x32) + C (32x32) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are BF16 float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_32x32x8_f16"></a>

**v_mfma_f32_32x32x8_f16**<br>
Multiply the 32x8 matrix in the first input by the 8x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x8) * B (8x32) + C (32x32) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are half-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_4x4x1_16b_f32"></a>

**v_mfma_f32_4x4x1_16b_f32**<br>
Multiply the 4x1 matrix in the first input by the 1x4 matrix in the second input and add the 4x4 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (4x1) * B (1x4) + C (4x4) @text  \fThis instruction performs 16 matrix multiplies.  Each operand contains 16 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are single-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_4x4x4_16b_bf16"></a>

**v_mfma_f32_4x4x4_16b_bf16**<br>
Multiply the 4x4 matrix in the first input by the 4x4 matrix in the second input and add the 4x4 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (4x4) * B (4x4) + C (4x4) @text  \fThis instruction performs 16 matrix multiplies.  Each operand contains 16 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are BF16 float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f32_4x4x4_16b_f16"></a>

**v_mfma_f32_4x4x4_16b_f16**<br>
Multiply the 4x4 matrix in the first input by the 4x4 matrix in the second input and add the 4x4 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (4x4) * B (4x4) + C (4x4) @text  \fThis instruction performs 16 matrix multiplies.  Each operand contains 16 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are half-precision float format.  Matrices C and D are single-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f64_16x16x4_f64"></a>

**v_mfma_f64_16x16x4_f64**<br>
Multiply the 16x4 matrix in the first input by the 4x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x4) * B (4x16) + C (16x16) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are double-precision float format.  Matrices C and D are double-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_f64_4x4x4_4b_f64"></a>

**v_mfma_f64_4x4x4_4b_f64**<br>
Multiply the 4x4 matrix in the first input by the 4x4 matrix in the second input and add the 4x4 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (4x4) * B (4x4) + C (4x4) @text  \fThis instruction performs 4 matrix multiplies.  Each operand contains 4 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are double-precision float format.  Matrices C and D are double-precision float format.

<a id="amdgpu_synid_gfx950_op_v_mfma_i32_16x16x32_i8"></a>

**v_mfma_i32_16x16x32_i8**<br>
Multiply the 16x32 matrix in the first input by the 32x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x32) * B (32x16) + C (16x16) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are signed 8-bit integer format.  Matrices C and D are signed 32-bit integer format.

<a id="amdgpu_synid_gfx950_op_v_mfma_i32_16x16x4_4b_i8"></a>

**v_mfma_i32_16x16x4_4b_i8**<br>
Multiply the 16x4 matrix in the first input by the 4x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x4) * B (4x16) + C (16x16) @text  \fThis instruction performs 4 matrix multiplies.  Each operand contains 4 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are signed 8-bit integer format.  Matrices C and D are signed 32-bit integer format.

<a id="amdgpu_synid_gfx950_op_v_mfma_i32_16x16x64_i8"></a>

**v_mfma_i32_16x16x64_i8**<br>
Multiply the 16x64 matrix in the first input by the 64x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x64) * B (64x16) + C (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrices A and B are signed 8-bit integer format.  Matrices C and D are signed 32-bit integer format.

<a id="amdgpu_synid_gfx950_op_v_mfma_i32_32x32x16_i8"></a>

**v_mfma_i32_32x32x16_i8**<br>
Multiply the 32x16 matrix in the first input by the 16x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x16) * B (16x32) + C (32x32) @text  \fEach operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.\fMatrices A and B are signed 8-bit integer format.  Matrices C and D are signed 32-bit integer format.

<a id="amdgpu_synid_gfx950_op_v_mfma_i32_32x32x32_i8"></a>

**v_mfma_i32_32x32x32_i8**<br>
Multiply the 32x32 matrix in the first input by the 32x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x32) * B (32x32) + C (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrices A and B are signed 8-bit integer format.  Matrices C and D are signed 32-bit integer format.

<a id="amdgpu_synid_gfx950_op_v_mfma_i32_32x32x4_2b_i8"></a>

**v_mfma_i32_32x32x4_2b_i8**<br>
Multiply the 32x4 matrix in the first input by the 4x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x4) * B (4x32) + C (32x32) @text  \fThis instruction performs 2 matrix multiplies.  Each operand contains 2 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are signed 8-bit integer format.  Matrices C and D are signed 32-bit integer format.

<a id="amdgpu_synid_gfx950_op_v_mfma_i32_4x4x4_16b_i8"></a>

**v_mfma_i32_4x4x4_16b_i8**<br>
Multiply the 4x4 matrix in the first input by the 4x4 matrix in the second input and add the 4x4 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (4x4) * B (4x4) + C (4x4) @text  \fThis instruction performs 16 matrix multiplies.  Each operand contains 16 matrices back to back, and each matrix has elements distributed across all lanes of the wave.  Each matrix multiple is computed and the row-column dot products are distributed across the vector ALU for higher performance.  The result matrices are stored back-to-back in the destination vector registers.\fMatrices A and B are signed 8-bit integer format.  Matrices C and D are signed 32-bit integer format.

<a id="amdgpu_synid_gfx950_op_v_pk_add_f16"></a>

**v_pk_add_f16**<br>
Add two packed half-precision float inputs component-wise and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_pk_add_f32"></a>

**v_pk_add_f32**<br>
Add two packed single-precision float inputs component-wise and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_pk_add_i16"></a>

**v_pk_add_i16**<br>
Add two packed signed 16-bit integer inputs component-wise and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_pk_add_u16"></a>

**v_pk_add_u16**<br>
Add two packed unsigned 16-bit integer inputs component-wise and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_pk_ashrrev_i16"></a>

**v_pk_ashrrev_i16**<br>
Given a packed shift count in the <i>first</i> vector input, calculate the component-wise arithmetic shift right (preserving sign bit) of the <i>second</i> packed vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_fma_f16"></a>

**v_pk_fma_f16**<br>
Multiply two packed half-precision float inputs component-wise and add a third input component-wise using fused multiply add, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_fma_f32"></a>

**v_pk_fma_f32**<br>
Multiply two packed single-precision float inputs component-wise and add a third input component-wise using fused multiply add, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_lshlrev_b16"></a>

**v_pk_lshlrev_b16**<br>
Given a packed shift count in the <i>first</i> vector input, calculate the component-wise logical shift left of the <i>second</i> packed vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_lshrrev_b16"></a>

**v_pk_lshrrev_b16**<br>
Given a packed shift count in the <i>first</i> vector input, calculate the component-wise logical shift right of the <i>second</i> packed vector input and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_mad_i16"></a>

**v_pk_mad_i16**<br>
Multiply two packed signed 16-bit integer inputs component-wise, add a packed signed 16-bit integer value from a third input component-wise, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_mad_u16"></a>

**v_pk_mad_u16**<br>
Multiply two packed unsigned 16-bit integer inputs component-wise, add a packed unsigned 16-bit integer value from a third input component-wise, and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_max_f16"></a>

**v_pk_max_f16**<br>
Select the component-wise maximum of two packed half-precision float inputs and store the selected values into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_max_i16"></a>

**v_pk_max_i16**<br>
Select the component-wise maximum of two packed signed 16-bit integer inputs and store the selected values into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_max_u16"></a>

**v_pk_max_u16**<br>
Select the component-wise maximum of two packed unsigned 16-bit integer inputs and store the selected values into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_maximum3_f16"></a>

**v_pk_maximum3_f16**<br>
Select the component-wise IEEE maximum() of three half-precision float inputs and store the result into a vector register.\fA signaling NaN in either argument is propagated to the result.

<a id="amdgpu_synid_gfx950_op_v_pk_min_f16"></a>

**v_pk_min_f16**<br>
Select the component-wise minimum of two packed half-precision float inputs and store the selected values into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_min_i16"></a>

**v_pk_min_i16**<br>
Select the component-wise minimum of two packed signed 16-bit integer inputs and store the selected values into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_min_u16"></a>

**v_pk_min_u16**<br>
Select the component-wise minimum of two packed unsigned 16-bit integer inputs and store the selected values into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_minimum3_f16"></a>

**v_pk_minimum3_f16**<br>
Select the component-wise IEEE minimum() of three half-precision float inputs and store the result into a vector register.\fA signaling NaN in either argument is propagated to the result.

<a id="amdgpu_synid_gfx950_op_v_pk_mov_b32"></a>

**v_pk_mov_b32**<br>
Move data from two vector inputs into two vector registers.

<a id="amdgpu_synid_gfx950_op_v_pk_mul_f16"></a>

**v_pk_mul_f16**<br>
Multiply two packed half-precision float inputs component-wise and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_mul_f32"></a>

**v_pk_mul_f32**<br>
Multiply two packed single-precision float inputs component-wise and store the result into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_mul_lo_u16"></a>

**v_pk_mul_lo_u16**<br>
Multiply two packed unsigned 16-bit integer inputs component-wise and store the low bits of each resulting component into a vector register.

<a id="amdgpu_synid_gfx950_op_v_pk_sub_i16"></a>

**v_pk_sub_i16**<br>
Subtract the second packed signed 16-bit integer input from the first input component-wise and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_pk_sub_u16"></a>

**v_pk_sub_u16**<br>
Subtract the second packed unsigned 16-bit integer input from the first input component-wise and store the result into a vector register.  No carry-in or carry-out support.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x128_bf8_bf8"></a>

**v_smfmac_f32_16x16x128_bf8_bf8**<br>
Multiply the 16x128 sparse matrix in the first input by the 128x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x128) * B (128x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x128_bf8_fp8"></a>

**v_smfmac_f32_16x16x128_bf8_fp8**<br>
Multiply the 16x128 sparse matrix in the first input by the 128x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x128) * B (128x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in FP8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x128_fp8_bf8"></a>

**v_smfmac_f32_16x16x128_fp8_bf8**<br>
Multiply the 16x128 sparse matrix in the first input by the 128x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x128) * B (128x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in FP8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x128_fp8_fp8"></a>

**v_smfmac_f32_16x16x128_fp8_fp8**<br>
Multiply the 16x128 sparse matrix in the first input by the 128x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x128) * B (128x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in FP8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in FP8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x32_bf16"></a>

**v_smfmac_f32_16x16x32_bf16**<br>
Multiply the 16x32 sparse matrix in the first input by the 32x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x32) * B (32x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF16 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF16 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x32_f16"></a>

**v_smfmac_f32_16x16x32_f16**<br>
Multiply the 16x32 sparse matrix in the first input by the 32x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x32) * B (32x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in half-precision float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in half-precision float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x64_bf16"></a>

**v_smfmac_f32_16x16x64_bf16**<br>
Multiply the 16x64 sparse matrix in the first input by the 64x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x64) * B (64x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF16 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF16 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x64_bf8_bf8"></a>

**v_smfmac_f32_16x16x64_bf8_bf8**<br>
Multiply the 16x64 sparse matrix in the first input by the 64x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x64) * B (64x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x64_bf8_fp8"></a>

**v_smfmac_f32_16x16x64_bf8_fp8**<br>
Multiply the 16x64 sparse matrix in the first input by the 64x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x64) * B (64x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in FP8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x64_f16"></a>

**v_smfmac_f32_16x16x64_f16**<br>
Multiply the 16x64 sparse matrix in the first input by the 64x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x64) * B (64x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in half-precision float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in half-precision float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x64_fp8_bf8"></a>

**v_smfmac_f32_16x16x64_fp8_bf8**<br>
Multiply the 16x64 sparse matrix in the first input by the 64x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x64) * B (64x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in FP8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_16x16x64_fp8_fp8"></a>

**v_smfmac_f32_16x16x64_fp8_fp8**<br>
Multiply the 16x64 sparse matrix in the first input by the 64x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x64) * B (64x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in FP8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in FP8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x16_bf16"></a>

**v_smfmac_f32_32x32x16_bf16**<br>
Multiply the 32x16 sparse matrix in the first input by the 16x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x16) * B (16x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF16 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF16 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x16_f16"></a>

**v_smfmac_f32_32x32x16_f16**<br>
Multiply the 32x16 sparse matrix in the first input by the 16x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x16) * B (16x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in half-precision float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in half-precision float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x32_bf16"></a>

**v_smfmac_f32_32x32x32_bf16**<br>
Multiply the 32x32 sparse matrix in the first input by the 32x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x32) * B (32x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF16 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF16 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x32_bf8_bf8"></a>

**v_smfmac_f32_32x32x32_bf8_bf8**<br>
Multiply the 32x32 sparse matrix in the first input by the 32x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x32) * B (32x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x32_bf8_fp8"></a>

**v_smfmac_f32_32x32x32_bf8_fp8**<br>
Multiply the 32x32 sparse matrix in the first input by the 32x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x32) * B (32x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in FP8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x32_f16"></a>

**v_smfmac_f32_32x32x32_f16**<br>
Multiply the 32x32 sparse matrix in the first input by the 32x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x32) * B (32x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in half-precision float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in half-precision float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x32_fp8_bf8"></a>

**v_smfmac_f32_32x32x32_fp8_bf8**<br>
Multiply the 32x32 sparse matrix in the first input by the 32x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x32) * B (32x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in FP8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x32_fp8_fp8"></a>

**v_smfmac_f32_32x32x32_fp8_fp8**<br>
Multiply the 32x32 sparse matrix in the first input by the 32x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x32) * B (32x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in FP8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in FP8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x64_bf8_bf8"></a>

**v_smfmac_f32_32x32x64_bf8_bf8**<br>
Multiply the 32x64 sparse matrix in the first input by the 64x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x64) * B (64x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x64_bf8_fp8"></a>

**v_smfmac_f32_32x32x64_bf8_fp8**<br>
Multiply the 32x64 sparse matrix in the first input by the 64x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x64) * B (64x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in BF8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in FP8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x64_fp8_bf8"></a>

**v_smfmac_f32_32x32x64_fp8_bf8**<br>
Multiply the 32x64 sparse matrix in the first input by the 64x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x64) * B (64x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in FP8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in BF8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_f32_32x32x64_fp8_fp8"></a>

**v_smfmac_f32_32x32x64_fp8_fp8**<br>
Multiply the 32x64 sparse matrix in the first input by the 64x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x64) * B (64x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in FP8 float format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in FP8 float format.  Matrix D is single-precision float format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_i32_16x16x128_i8"></a>

**v_smfmac_i32_16x16x128_i8**<br>
Multiply the 16x128 sparse matrix in the first input by the 128x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x128) * B (128x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in signed 8-bit integer format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in signed 8-bit integer format.  Matrix D is signed 32-bit integer format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_i32_16x16x64_i8"></a>

**v_smfmac_i32_16x16x64_i8**<br>
Multiply the 16x64 sparse matrix in the first input by the 64x16 matrix in the second input and accumulate the result into the 16x16 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 16x64) * B (64x16) + D (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in signed 8-bit integer format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in signed 8-bit integer format.  Matrix D is signed 32-bit integer format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_i32_32x32x32_i8"></a>

**v_smfmac_i32_32x32x32_i8**<br>
Multiply the 32x32 sparse matrix in the first input by the 32x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x32) * B (32x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in signed 8-bit integer format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in signed 8-bit integer format.  Matrix D is signed 32-bit integer format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

<a id="amdgpu_synid_gfx950_op_v_smfmac_i32_32x32x64_i8"></a>

**v_smfmac_i32_32x32x64_i8**<br>
Multiply the 32x64 sparse matrix in the first input by the 64x32 matrix in the second input and accumulate the result into the 32x32 matrix stored in the destination registers using fused multiply add.  Sparse indexes for the first matrix are given in the third input.  @code D = A (sparse 32x64) * B (64x32) + D (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A is a sparse matrix in signed 8-bit integer format, consuming half the physical storage of a dense matrix with same dimensions.  Matrix B is a dense matrix in signed 8-bit integer format.  Matrix D is signed 32-bit integer format and is both the output and the accumulate input.  2 out of every 4 elements on the K axis of matrix A are zero.  The sparse indexes are used to determine which 2 elements are zero.

## VOP3PX2

<a id="amdgpu_synid_gfx950_op_v_mfma_scale_f32_16x16x128_f8f6f4"></a>

**v_mfma_scale_f32_16x16x128_f8f6f4**<br>
Multiply the 16x128 matrix in the first input by the 128x16 matrix in the second input and add the 16x16 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (16x128) * B (128x16) + C (16x16) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A may be one of several small float formats determined by CBSZ.  Matrix B may be one of several small float formats determined by BLGP.  The formats are selected via the following table:@tabbing{16}0 \tFP8 E4M3\n1   \tFP8 E5M2\n2   \tFP6 E2M3\n3   \tFP6 E3M2\n4   \tFP4 E2M1\n@endtabbingMatrices C and D are single-precision float format.  Scale values come from the last two operands of the instruction.  The scale inputs consist of four sets of scale values distributed across 64 lanes.  OPSEL and OPSEL_HI are used to determine which set of scale values are used for Matrix A and Matrix B.  @code\T { OPSEL_HI[0], OPSEL[0] } sets Matrix A scale values\n { OPSEL_HI[1], OPSEL[1] } sets Matrix B scale values\n \n 00: use byte 0 of each lane\n 01: use byte 1 of each lane\n 10: use byte 2 of each lane\n 11: use byte 3 of each lane\n @text  If a scale input is a scalar operand then a single scale value is used for all matrix values.  The scale value comes from bits [30:23] of the scalar input.

<a id="amdgpu_synid_gfx950_op_v_mfma_scale_f32_32x32x64_f8f6f4"></a>

**v_mfma_scale_f32_32x32x64_f8f6f4**<br>
Multiply the 32x64 matrix in the first input by the 64x32 matrix in the second input and add the 32x32 matrix in the third input using fused multiply add.  Store the resulting matrix into vector registers.  @code D = A (32x64) * B (64x32) + C (32x32) @text  Each operand contains a single matrix whose elements are distributed across all lanes of the wave.  A single matrix multiply is computed and the row-column dot products are distributed across the vector ALU for higher performance.  Matrix A may be one of several small float formats determined by CBSZ.  Matrix B may be one of several small float formats determined by BLGP.  The formats are selected via the following table:@tabbing{16}0 \tFP8 E4M3\n1   \tFP8 E5M2\n2   \tFP6 E2M3\n3   \tFP6 E3M2\n4   \tFP4 E2M1\n@endtabbingMatrices C and D are single-precision float format.  Scale values come from the last two operands of the instruction.  The scale inputs consist of four sets of scale values distributed across 64 lanes.  OPSEL and OPSEL_HI are used to determine which set of scale values are used for Matrix A and Matrix B.  @code\T { OPSEL_HI[0], OPSEL[0] } sets Matrix A scale values\n { OPSEL_HI[1], OPSEL[1] } sets Matrix B scale values\n \n 00: use byte 0 of each lane\n 01: use byte 1 of each lane\n 10: use byte 2 of each lane\n 11: use byte 3 of each lane\n @text  If a scale input is a scalar operand then a single scale value is used for all matrix values.  The scale value comes from bits [30:23] of the scalar input.

## VOPC

<a id="amdgpu_synid_gfx950_op_v_cmp_class_f16"></a>

**v_cmp_class_f16**<br>
Evaluate the IEEE numeric class function specified as a 10 bit mask in the second input on the first input, a half-precision float, and set the per-lane condition code to the result.  Store the result into  VCC or a scalar register.  The IEEE class function reports true if the floating point value is <em>any</> of the numeric types selected in the 10 bit mask according to the following list:@tabbing{15}S1.u[0] \tvalue is a signaling NAN.\nS1.u[1] \tvalue is a quiet NAN.\nS1.u[2] \tvalue is negative infinity.\nS1.u[3] \tvalue is a negative normal value.\nS1.u[4] \tvalue is a negative denormal value.\nS1.u[5] \tvalue is negative zero.\nS1.u[6] \tvalue is positive zero.\nS1.u[7] \tvalue is a positive denormal value.\nS1.u[8] \tvalue is a positive normal value.\nS1.u[9] \tvalue is positive infinity.\n@endtabbing

<a id="amdgpu_synid_gfx950_op_v_cmp_class_f16_sdwa"></a>

**v_cmp_class_f16_sdwa**<br>
See v_cmp_class_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_class_f32"></a>

**v_cmp_class_f32**<br>
Evaluate the IEEE numeric class function specified as a 10 bit mask in the second input on the first input, a single-precision float, and set the per-lane condition code to the result.  Store the result into  VCC or a scalar register.  The IEEE class function reports true if the floating point value is <em>any</> of the numeric types selected in the 10 bit mask according to the following list:@tabbing{15}S1.u[0] \tvalue is a signaling NAN.\nS1.u[1] \tvalue is a quiet NAN.\nS1.u[2] \tvalue is negative infinity.\nS1.u[3] \tvalue is a negative normal value.\nS1.u[4] \tvalue is a negative denormal value.\nS1.u[5] \tvalue is negative zero.\nS1.u[6] \tvalue is positive zero.\nS1.u[7] \tvalue is a positive denormal value.\nS1.u[8] \tvalue is a positive normal value.\nS1.u[9] \tvalue is positive infinity.\n@endtabbing

<a id="amdgpu_synid_gfx950_op_v_cmp_class_f32_sdwa"></a>

**v_cmp_class_f32_sdwa**<br>
See v_cmp_class_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_class_f64"></a>

**v_cmp_class_f64**<br>
Evaluate the IEEE numeric class function specified as a 10 bit mask in the second input on the first input, a double-precision float, and set the per-lane condition code to the result.  Store the result into  VCC or a scalar register.  The IEEE class function reports true if the floating point value is <em>any</> of the numeric types selected in the 10 bit mask according to the following list:@tabbing{15}S1.u[0] \tvalue is a signaling NAN.\nS1.u[1] \tvalue is a quiet NAN.\nS1.u[2] \tvalue is negative infinity.\nS1.u[3] \tvalue is a negative normal value.\nS1.u[4] \tvalue is a negative denormal value.\nS1.u[5] \tvalue is negative zero.\nS1.u[6] \tvalue is positive zero.\nS1.u[7] \tvalue is a positive denormal value.\nS1.u[8] \tvalue is a positive normal value.\nS1.u[9] \tvalue is positive infinity.\n@endtabbing

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_f16"></a>

**v_cmp_eq_f16**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_f16_sdwa"></a>

**v_cmp_eq_f16_sdwa**<br>
See v_cmp_eq_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_f32"></a>

**v_cmp_eq_f32**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_f32_sdwa"></a>

**v_cmp_eq_f32_sdwa**<br>
See v_cmp_eq_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_f64"></a>

**v_cmp_eq_f64**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_i16"></a>

**v_cmp_eq_i16**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_i16_sdwa"></a>

**v_cmp_eq_i16_sdwa**<br>
See v_cmp_eq_i16.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_i32"></a>

**v_cmp_eq_i32**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_i32_sdwa"></a>

**v_cmp_eq_i32_sdwa**<br>
See v_cmp_eq_i32.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_i64"></a>

**v_cmp_eq_i64**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_u16"></a>

**v_cmp_eq_u16**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_u16_sdwa"></a>

**v_cmp_eq_u16_sdwa**<br>
See v_cmp_eq_u16.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_u32"></a>

**v_cmp_eq_u32**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_u32_sdwa"></a>

**v_cmp_eq_u32_sdwa**<br>
See v_cmp_eq_u32.

<a id="amdgpu_synid_gfx950_op_v_cmp_eq_u64"></a>

**v_cmp_eq_u64**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_f16"></a>

**v_cmp_f_f16**<br>
Set the per-lane condition code to 0. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_f16_sdwa"></a>

**v_cmp_f_f16_sdwa**<br>
See v_cmp_f_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_f32"></a>

**v_cmp_f_f32**<br>
Set the per-lane condition code to 0. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_f32_sdwa"></a>

**v_cmp_f_f32_sdwa**<br>
See v_cmp_f_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_f64"></a>

**v_cmp_f_f64**<br>
Set the per-lane condition code to 0. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_i16"></a>

**v_cmp_f_i16**<br>
Set the per-lane condition code to 0. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_i16_sdwa"></a>

**v_cmp_f_i16_sdwa**<br>
See v_cmp_f_i16.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_i32"></a>

**v_cmp_f_i32**<br>
Set the per-lane condition code to 0. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_i32_sdwa"></a>

**v_cmp_f_i32_sdwa**<br>
See v_cmp_f_i32.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_i64"></a>

**v_cmp_f_i64**<br>
Set the per-lane condition code to 0. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_u16"></a>

**v_cmp_f_u16**<br>
Set the per-lane condition code to 0. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_u16_sdwa"></a>

**v_cmp_f_u16_sdwa**<br>
See v_cmp_f_u16.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_u32"></a>

**v_cmp_f_u32**<br>
Set the per-lane condition code to 0. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_u32_sdwa"></a>

**v_cmp_f_u32_sdwa**<br>
See v_cmp_f_u32.

<a id="amdgpu_synid_gfx950_op_v_cmp_f_u64"></a>

**v_cmp_f_u64**<br>
Set the per-lane condition code to 0. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_f16"></a>

**v_cmp_ge_f16**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_f16_sdwa"></a>

**v_cmp_ge_f16_sdwa**<br>
See v_cmp_ge_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_f32"></a>

**v_cmp_ge_f32**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_f32_sdwa"></a>

**v_cmp_ge_f32_sdwa**<br>
See v_cmp_ge_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_f64"></a>

**v_cmp_ge_f64**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_i16"></a>

**v_cmp_ge_i16**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_i16_sdwa"></a>

**v_cmp_ge_i16_sdwa**<br>
See v_cmp_ge_i16.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_i32"></a>

**v_cmp_ge_i32**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_i32_sdwa"></a>

**v_cmp_ge_i32_sdwa**<br>
See v_cmp_ge_i32.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_i64"></a>

**v_cmp_ge_i64**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_u16"></a>

**v_cmp_ge_u16**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_u16_sdwa"></a>

**v_cmp_ge_u16_sdwa**<br>
See v_cmp_ge_u16.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_u32"></a>

**v_cmp_ge_u32**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_u32_sdwa"></a>

**v_cmp_ge_u32_sdwa**<br>
See v_cmp_ge_u32.

<a id="amdgpu_synid_gfx950_op_v_cmp_ge_u64"></a>

**v_cmp_ge_u64**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_f16"></a>

**v_cmp_gt_f16**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_f16_sdwa"></a>

**v_cmp_gt_f16_sdwa**<br>
See v_cmp_gt_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_f32"></a>

**v_cmp_gt_f32**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_f32_sdwa"></a>

**v_cmp_gt_f32_sdwa**<br>
See v_cmp_gt_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_f64"></a>

**v_cmp_gt_f64**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_i16"></a>

**v_cmp_gt_i16**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_i16_sdwa"></a>

**v_cmp_gt_i16_sdwa**<br>
See v_cmp_gt_i16.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_i32"></a>

**v_cmp_gt_i32**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_i32_sdwa"></a>

**v_cmp_gt_i32_sdwa**<br>
See v_cmp_gt_i32.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_i64"></a>

**v_cmp_gt_i64**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_u16"></a>

**v_cmp_gt_u16**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_u16_sdwa"></a>

**v_cmp_gt_u16_sdwa**<br>
See v_cmp_gt_u16.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_u32"></a>

**v_cmp_gt_u32**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_u32_sdwa"></a>

**v_cmp_gt_u32_sdwa**<br>
See v_cmp_gt_u32.

<a id="amdgpu_synid_gfx950_op_v_cmp_gt_u64"></a>

**v_cmp_gt_u64**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_f16"></a>

**v_cmp_le_f16**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_f16_sdwa"></a>

**v_cmp_le_f16_sdwa**<br>
See v_cmp_le_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_f32"></a>

**v_cmp_le_f32**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_f32_sdwa"></a>

**v_cmp_le_f32_sdwa**<br>
See v_cmp_le_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_f64"></a>

**v_cmp_le_f64**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_i16"></a>

**v_cmp_le_i16**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_i16_sdwa"></a>

**v_cmp_le_i16_sdwa**<br>
See v_cmp_le_i16.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_i32"></a>

**v_cmp_le_i32**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_i32_sdwa"></a>

**v_cmp_le_i32_sdwa**<br>
See v_cmp_le_i32.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_i64"></a>

**v_cmp_le_i64**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_u16"></a>

**v_cmp_le_u16**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_u16_sdwa"></a>

**v_cmp_le_u16_sdwa**<br>
See v_cmp_le_u16.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_u32"></a>

**v_cmp_le_u32**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_u32_sdwa"></a>

**v_cmp_le_u32_sdwa**<br>
See v_cmp_le_u32.

<a id="amdgpu_synid_gfx950_op_v_cmp_le_u64"></a>

**v_cmp_le_u64**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lg_f16"></a>

**v_cmp_lg_f16**<br>
Set the per-lane condition code to 1 iff the first input is less than or greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lg_f16_sdwa"></a>

**v_cmp_lg_f16_sdwa**<br>
See v_cmp_lg_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_lg_f32"></a>

**v_cmp_lg_f32**<br>
Set the per-lane condition code to 1 iff the first input is less than or greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lg_f32_sdwa"></a>

**v_cmp_lg_f32_sdwa**<br>
See v_cmp_lg_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_lg_f64"></a>

**v_cmp_lg_f64**<br>
Set the per-lane condition code to 1 iff the first input is less than or greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_f16"></a>

**v_cmp_lt_f16**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_f16_sdwa"></a>

**v_cmp_lt_f16_sdwa**<br>
See v_cmp_lt_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_f32"></a>

**v_cmp_lt_f32**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_f32_sdwa"></a>

**v_cmp_lt_f32_sdwa**<br>
See v_cmp_lt_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_f64"></a>

**v_cmp_lt_f64**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_i16"></a>

**v_cmp_lt_i16**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_i16_sdwa"></a>

**v_cmp_lt_i16_sdwa**<br>
See v_cmp_lt_i16.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_i32"></a>

**v_cmp_lt_i32**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_i32_sdwa"></a>

**v_cmp_lt_i32_sdwa**<br>
See v_cmp_lt_i32.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_i64"></a>

**v_cmp_lt_i64**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_u16"></a>

**v_cmp_lt_u16**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_u16_sdwa"></a>

**v_cmp_lt_u16_sdwa**<br>
See v_cmp_lt_u16.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_u32"></a>

**v_cmp_lt_u32**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_u32_sdwa"></a>

**v_cmp_lt_u32_sdwa**<br>
See v_cmp_lt_u32.

<a id="amdgpu_synid_gfx950_op_v_cmp_lt_u64"></a>

**v_cmp_lt_u64**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_i16"></a>

**v_cmp_ne_i16**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_i16_sdwa"></a>

**v_cmp_ne_i16_sdwa**<br>
See v_cmp_ne_i16.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_i32"></a>

**v_cmp_ne_i32**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_i32_sdwa"></a>

**v_cmp_ne_i32_sdwa**<br>
See v_cmp_ne_i32.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_i64"></a>

**v_cmp_ne_i64**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_u16"></a>

**v_cmp_ne_u16**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_u16_sdwa"></a>

**v_cmp_ne_u16_sdwa**<br>
See v_cmp_ne_u16.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_u32"></a>

**v_cmp_ne_u32**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_u32_sdwa"></a>

**v_cmp_ne_u32_sdwa**<br>
See v_cmp_ne_u32.

<a id="amdgpu_synid_gfx950_op_v_cmp_ne_u64"></a>

**v_cmp_ne_u64**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_neq_f16"></a>

**v_cmp_neq_f16**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_neq_f16_sdwa"></a>

**v_cmp_neq_f16_sdwa**<br>
See v_cmp_neq_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_neq_f32"></a>

**v_cmp_neq_f32**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_neq_f32_sdwa"></a>

**v_cmp_neq_f32_sdwa**<br>
See v_cmp_neq_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_neq_f64"></a>

**v_cmp_neq_f64**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nge_f16"></a>

**v_cmp_nge_f16**<br>
Set the per-lane condition code to 1 iff the first input is not greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nge_f16_sdwa"></a>

**v_cmp_nge_f16_sdwa**<br>
See v_cmp_nge_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_nge_f32"></a>

**v_cmp_nge_f32**<br>
Set the per-lane condition code to 1 iff the first input is not greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nge_f32_sdwa"></a>

**v_cmp_nge_f32_sdwa**<br>
See v_cmp_nge_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_nge_f64"></a>

**v_cmp_nge_f64**<br>
Set the per-lane condition code to 1 iff the first input is not greater than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ngt_f16"></a>

**v_cmp_ngt_f16**<br>
Set the per-lane condition code to 1 iff the first input is not greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ngt_f16_sdwa"></a>

**v_cmp_ngt_f16_sdwa**<br>
See v_cmp_ngt_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_ngt_f32"></a>

**v_cmp_ngt_f32**<br>
Set the per-lane condition code to 1 iff the first input is not greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_ngt_f32_sdwa"></a>

**v_cmp_ngt_f32_sdwa**<br>
See v_cmp_ngt_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_ngt_f64"></a>

**v_cmp_ngt_f64**<br>
Set the per-lane condition code to 1 iff the first input is not greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nle_f16"></a>

**v_cmp_nle_f16**<br>
Set the per-lane condition code to 1 iff the first input is not less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nle_f16_sdwa"></a>

**v_cmp_nle_f16_sdwa**<br>
See v_cmp_nle_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_nle_f32"></a>

**v_cmp_nle_f32**<br>
Set the per-lane condition code to 1 iff the first input is not less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nle_f32_sdwa"></a>

**v_cmp_nle_f32_sdwa**<br>
See v_cmp_nle_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_nle_f64"></a>

**v_cmp_nle_f64**<br>
Set the per-lane condition code to 1 iff the first input is not less than or equal to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlg_f16"></a>

**v_cmp_nlg_f16**<br>
Set the per-lane condition code to 1 iff the first input is not less than or greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlg_f16_sdwa"></a>

**v_cmp_nlg_f16_sdwa**<br>
See v_cmp_nlg_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlg_f32"></a>

**v_cmp_nlg_f32**<br>
Set the per-lane condition code to 1 iff the first input is not less than or greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlg_f32_sdwa"></a>

**v_cmp_nlg_f32_sdwa**<br>
See v_cmp_nlg_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlg_f64"></a>

**v_cmp_nlg_f64**<br>
Set the per-lane condition code to 1 iff the first input is not less than or greater than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlt_f16"></a>

**v_cmp_nlt_f16**<br>
Set the per-lane condition code to 1 iff the first input is not less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlt_f16_sdwa"></a>

**v_cmp_nlt_f16_sdwa**<br>
See v_cmp_nlt_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlt_f32"></a>

**v_cmp_nlt_f32**<br>
Set the per-lane condition code to 1 iff the first input is not less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlt_f32_sdwa"></a>

**v_cmp_nlt_f32_sdwa**<br>
See v_cmp_nlt_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_nlt_f64"></a>

**v_cmp_nlt_f64**<br>
Set the per-lane condition code to 1 iff the first input is not less than the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_o_f16"></a>

**v_cmp_o_f16**<br>
Set the per-lane condition code to 1 iff the first input is orderable to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_o_f16_sdwa"></a>

**v_cmp_o_f16_sdwa**<br>
See v_cmp_o_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_o_f32"></a>

**v_cmp_o_f32**<br>
Set the per-lane condition code to 1 iff the first input is orderable to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_o_f32_sdwa"></a>

**v_cmp_o_f32_sdwa**<br>
See v_cmp_o_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_o_f64"></a>

**v_cmp_o_f64**<br>
Set the per-lane condition code to 1 iff the first input is orderable to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_i16"></a>

**v_cmp_t_i16**<br>
Set the per-lane condition code to 1. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_i16_sdwa"></a>

**v_cmp_t_i16_sdwa**<br>
See v_cmp_t_i16.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_i32"></a>

**v_cmp_t_i32**<br>
Set the per-lane condition code to 1. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_i32_sdwa"></a>

**v_cmp_t_i32_sdwa**<br>
See v_cmp_t_i32.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_i64"></a>

**v_cmp_t_i64**<br>
Set the per-lane condition code to 1. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_u16"></a>

**v_cmp_t_u16**<br>
Set the per-lane condition code to 1. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_u16_sdwa"></a>

**v_cmp_t_u16_sdwa**<br>
See v_cmp_t_u16.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_u32"></a>

**v_cmp_t_u32**<br>
Set the per-lane condition code to 1. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_u32_sdwa"></a>

**v_cmp_t_u32_sdwa**<br>
See v_cmp_t_u32.

<a id="amdgpu_synid_gfx950_op_v_cmp_t_u64"></a>

**v_cmp_t_u64**<br>
Set the per-lane condition code to 1. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_tru_f16"></a>

**v_cmp_tru_f16**<br>
Set the per-lane condition code to 1. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_tru_f16_sdwa"></a>

**v_cmp_tru_f16_sdwa**<br>
See v_cmp_tru_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_tru_f32"></a>

**v_cmp_tru_f32**<br>
Set the per-lane condition code to 1. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_tru_f32_sdwa"></a>

**v_cmp_tru_f32_sdwa**<br>
See v_cmp_tru_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_tru_f64"></a>

**v_cmp_tru_f64**<br>
Set the per-lane condition code to 1. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_u_f16"></a>

**v_cmp_u_f16**<br>
Set the per-lane condition code to 1 iff the first input is not orderable to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_u_f16_sdwa"></a>

**v_cmp_u_f16_sdwa**<br>
See v_cmp_u_f16.

<a id="amdgpu_synid_gfx950_op_v_cmp_u_f32"></a>

**v_cmp_u_f32**<br>
Set the per-lane condition code to 1 iff the first input is not orderable to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmp_u_f32_sdwa"></a>

**v_cmp_u_f32_sdwa**<br>
See v_cmp_u_f32.

<a id="amdgpu_synid_gfx950_op_v_cmp_u_f64"></a>

**v_cmp_u_f64**<br>
Set the per-lane condition code to 1 iff the first input is not orderable to the second input. Store the result into  VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_class_f16"></a>

**v_cmpx_class_f16**<br>
Evaluate the IEEE numeric class function specified as a 10 bit mask in the second input on the first input, a half-precision float, and set the per-lane condition code to the result.  Store the result into the EXEC mask and to VCC or a scalar register.  The IEEE class function reports true if the floating point value is <em>any</> of the numeric types selected in the 10 bit mask according to the following list:@tabbing{15}S1.u[0] \tvalue is a signaling NAN.\nS1.u[1] \tvalue is a quiet NAN.\nS1.u[2] \tvalue is negative infinity.\nS1.u[3] \tvalue is a negative normal value.\nS1.u[4] \tvalue is a negative denormal value.\nS1.u[5] \tvalue is negative zero.\nS1.u[6] \tvalue is positive zero.\nS1.u[7] \tvalue is a positive denormal value.\nS1.u[8] \tvalue is a positive normal value.\nS1.u[9] \tvalue is positive infinity.\n@endtabbing

<a id="amdgpu_synid_gfx950_op_v_cmpx_class_f16_sdwa"></a>

**v_cmpx_class_f16_sdwa**<br>
See v_cmpx_class_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_class_f32"></a>

**v_cmpx_class_f32**<br>
Evaluate the IEEE numeric class function specified as a 10 bit mask in the second input on the first input, a single-precision float, and set the per-lane condition code to the result.  Store the result into the EXEC mask and to VCC or a scalar register.  The IEEE class function reports true if the floating point value is <em>any</> of the numeric types selected in the 10 bit mask according to the following list:@tabbing{15}S1.u[0] \tvalue is a signaling NAN.\nS1.u[1] \tvalue is a quiet NAN.\nS1.u[2] \tvalue is negative infinity.\nS1.u[3] \tvalue is a negative normal value.\nS1.u[4] \tvalue is a negative denormal value.\nS1.u[5] \tvalue is negative zero.\nS1.u[6] \tvalue is positive zero.\nS1.u[7] \tvalue is a positive denormal value.\nS1.u[8] \tvalue is a positive normal value.\nS1.u[9] \tvalue is positive infinity.\n@endtabbing

<a id="amdgpu_synid_gfx950_op_v_cmpx_class_f32_sdwa"></a>

**v_cmpx_class_f32_sdwa**<br>
See v_cmpx_class_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_class_f64"></a>

**v_cmpx_class_f64**<br>
Evaluate the IEEE numeric class function specified as a 10 bit mask in the second input on the first input, a double-precision float, and set the per-lane condition code to the result.  Store the result into the EXEC mask and to VCC or a scalar register.  The IEEE class function reports true if the floating point value is <em>any</> of the numeric types selected in the 10 bit mask according to the following list:@tabbing{15}S1.u[0] \tvalue is a signaling NAN.\nS1.u[1] \tvalue is a quiet NAN.\nS1.u[2] \tvalue is negative infinity.\nS1.u[3] \tvalue is a negative normal value.\nS1.u[4] \tvalue is a negative denormal value.\nS1.u[5] \tvalue is negative zero.\nS1.u[6] \tvalue is positive zero.\nS1.u[7] \tvalue is a positive denormal value.\nS1.u[8] \tvalue is a positive normal value.\nS1.u[9] \tvalue is positive infinity.\n@endtabbing

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_f16"></a>

**v_cmpx_eq_f16**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_f16_sdwa"></a>

**v_cmpx_eq_f16_sdwa**<br>
See v_cmpx_eq_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_f32"></a>

**v_cmpx_eq_f32**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_f32_sdwa"></a>

**v_cmpx_eq_f32_sdwa**<br>
See v_cmpx_eq_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_f64"></a>

**v_cmpx_eq_f64**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_i16"></a>

**v_cmpx_eq_i16**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_i16_sdwa"></a>

**v_cmpx_eq_i16_sdwa**<br>
See v_cmpx_eq_i16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_i32"></a>

**v_cmpx_eq_i32**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_i32_sdwa"></a>

**v_cmpx_eq_i32_sdwa**<br>
See v_cmpx_eq_i32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_i64"></a>

**v_cmpx_eq_i64**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_u16"></a>

**v_cmpx_eq_u16**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_u16_sdwa"></a>

**v_cmpx_eq_u16_sdwa**<br>
See v_cmpx_eq_u16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_u32"></a>

**v_cmpx_eq_u32**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_u32_sdwa"></a>

**v_cmpx_eq_u32_sdwa**<br>
See v_cmpx_eq_u32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_eq_u64"></a>

**v_cmpx_eq_u64**<br>
Set the per-lane condition code to 1 iff the first input is equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_f16"></a>

**v_cmpx_f_f16**<br>
Set the per-lane condition code to 0. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_f16_sdwa"></a>

**v_cmpx_f_f16_sdwa**<br>
See v_cmpx_f_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_f32"></a>

**v_cmpx_f_f32**<br>
Set the per-lane condition code to 0. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_f32_sdwa"></a>

**v_cmpx_f_f32_sdwa**<br>
See v_cmpx_f_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_f64"></a>

**v_cmpx_f_f64**<br>
Set the per-lane condition code to 0. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_i16"></a>

**v_cmpx_f_i16**<br>
Set the per-lane condition code to 0. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_i16_sdwa"></a>

**v_cmpx_f_i16_sdwa**<br>
See v_cmpx_f_i16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_i32"></a>

**v_cmpx_f_i32**<br>
Set the per-lane condition code to 0. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_i32_sdwa"></a>

**v_cmpx_f_i32_sdwa**<br>
See v_cmpx_f_i32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_i64"></a>

**v_cmpx_f_i64**<br>
Set the per-lane condition code to 0. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_u16"></a>

**v_cmpx_f_u16**<br>
Set the per-lane condition code to 0. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_u16_sdwa"></a>

**v_cmpx_f_u16_sdwa**<br>
See v_cmpx_f_u16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_u32"></a>

**v_cmpx_f_u32**<br>
Set the per-lane condition code to 0. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_u32_sdwa"></a>

**v_cmpx_f_u32_sdwa**<br>
See v_cmpx_f_u32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_f_u64"></a>

**v_cmpx_f_u64**<br>
Set the per-lane condition code to 0. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_f16"></a>

**v_cmpx_ge_f16**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_f16_sdwa"></a>

**v_cmpx_ge_f16_sdwa**<br>
See v_cmpx_ge_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_f32"></a>

**v_cmpx_ge_f32**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_f32_sdwa"></a>

**v_cmpx_ge_f32_sdwa**<br>
See v_cmpx_ge_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_f64"></a>

**v_cmpx_ge_f64**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_i16"></a>

**v_cmpx_ge_i16**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_i16_sdwa"></a>

**v_cmpx_ge_i16_sdwa**<br>
See v_cmpx_ge_i16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_i32"></a>

**v_cmpx_ge_i32**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_i32_sdwa"></a>

**v_cmpx_ge_i32_sdwa**<br>
See v_cmpx_ge_i32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_i64"></a>

**v_cmpx_ge_i64**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_u16"></a>

**v_cmpx_ge_u16**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_u16_sdwa"></a>

**v_cmpx_ge_u16_sdwa**<br>
See v_cmpx_ge_u16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_u32"></a>

**v_cmpx_ge_u32**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_u32_sdwa"></a>

**v_cmpx_ge_u32_sdwa**<br>
See v_cmpx_ge_u32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ge_u64"></a>

**v_cmpx_ge_u64**<br>
Set the per-lane condition code to 1 iff the first input is greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_f16"></a>

**v_cmpx_gt_f16**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_f16_sdwa"></a>

**v_cmpx_gt_f16_sdwa**<br>
See v_cmpx_gt_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_f32"></a>

**v_cmpx_gt_f32**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_f32_sdwa"></a>

**v_cmpx_gt_f32_sdwa**<br>
See v_cmpx_gt_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_f64"></a>

**v_cmpx_gt_f64**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_i16"></a>

**v_cmpx_gt_i16**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_i16_sdwa"></a>

**v_cmpx_gt_i16_sdwa**<br>
See v_cmpx_gt_i16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_i32"></a>

**v_cmpx_gt_i32**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_i32_sdwa"></a>

**v_cmpx_gt_i32_sdwa**<br>
See v_cmpx_gt_i32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_i64"></a>

**v_cmpx_gt_i64**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_u16"></a>

**v_cmpx_gt_u16**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_u16_sdwa"></a>

**v_cmpx_gt_u16_sdwa**<br>
See v_cmpx_gt_u16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_u32"></a>

**v_cmpx_gt_u32**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_u32_sdwa"></a>

**v_cmpx_gt_u32_sdwa**<br>
See v_cmpx_gt_u32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_gt_u64"></a>

**v_cmpx_gt_u64**<br>
Set the per-lane condition code to 1 iff the first input is greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_f16"></a>

**v_cmpx_le_f16**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_f16_sdwa"></a>

**v_cmpx_le_f16_sdwa**<br>
See v_cmpx_le_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_f32"></a>

**v_cmpx_le_f32**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_f32_sdwa"></a>

**v_cmpx_le_f32_sdwa**<br>
See v_cmpx_le_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_f64"></a>

**v_cmpx_le_f64**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_i16"></a>

**v_cmpx_le_i16**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_i16_sdwa"></a>

**v_cmpx_le_i16_sdwa**<br>
See v_cmpx_le_i16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_i32"></a>

**v_cmpx_le_i32**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_i32_sdwa"></a>

**v_cmpx_le_i32_sdwa**<br>
See v_cmpx_le_i32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_i64"></a>

**v_cmpx_le_i64**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_u16"></a>

**v_cmpx_le_u16**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_u16_sdwa"></a>

**v_cmpx_le_u16_sdwa**<br>
See v_cmpx_le_u16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_u32"></a>

**v_cmpx_le_u32**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_u32_sdwa"></a>

**v_cmpx_le_u32_sdwa**<br>
See v_cmpx_le_u32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_le_u64"></a>

**v_cmpx_le_u64**<br>
Set the per-lane condition code to 1 iff the first input is less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lg_f16"></a>

**v_cmpx_lg_f16**<br>
Set the per-lane condition code to 1 iff the first input is less than or greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lg_f16_sdwa"></a>

**v_cmpx_lg_f16_sdwa**<br>
See v_cmpx_lg_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lg_f32"></a>

**v_cmpx_lg_f32**<br>
Set the per-lane condition code to 1 iff the first input is less than or greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lg_f32_sdwa"></a>

**v_cmpx_lg_f32_sdwa**<br>
See v_cmpx_lg_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lg_f64"></a>

**v_cmpx_lg_f64**<br>
Set the per-lane condition code to 1 iff the first input is less than or greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_f16"></a>

**v_cmpx_lt_f16**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_f16_sdwa"></a>

**v_cmpx_lt_f16_sdwa**<br>
See v_cmpx_lt_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_f32"></a>

**v_cmpx_lt_f32**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_f32_sdwa"></a>

**v_cmpx_lt_f32_sdwa**<br>
See v_cmpx_lt_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_f64"></a>

**v_cmpx_lt_f64**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_i16"></a>

**v_cmpx_lt_i16**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_i16_sdwa"></a>

**v_cmpx_lt_i16_sdwa**<br>
See v_cmpx_lt_i16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_i32"></a>

**v_cmpx_lt_i32**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_i32_sdwa"></a>

**v_cmpx_lt_i32_sdwa**<br>
See v_cmpx_lt_i32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_i64"></a>

**v_cmpx_lt_i64**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_u16"></a>

**v_cmpx_lt_u16**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_u16_sdwa"></a>

**v_cmpx_lt_u16_sdwa**<br>
See v_cmpx_lt_u16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_u32"></a>

**v_cmpx_lt_u32**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_u32_sdwa"></a>

**v_cmpx_lt_u32_sdwa**<br>
See v_cmpx_lt_u32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_lt_u64"></a>

**v_cmpx_lt_u64**<br>
Set the per-lane condition code to 1 iff the first input is less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_i16"></a>

**v_cmpx_ne_i16**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_i16_sdwa"></a>

**v_cmpx_ne_i16_sdwa**<br>
See v_cmpx_ne_i16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_i32"></a>

**v_cmpx_ne_i32**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_i32_sdwa"></a>

**v_cmpx_ne_i32_sdwa**<br>
See v_cmpx_ne_i32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_i64"></a>

**v_cmpx_ne_i64**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_u16"></a>

**v_cmpx_ne_u16**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_u16_sdwa"></a>

**v_cmpx_ne_u16_sdwa**<br>
See v_cmpx_ne_u16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_u32"></a>

**v_cmpx_ne_u32**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_u32_sdwa"></a>

**v_cmpx_ne_u32_sdwa**<br>
See v_cmpx_ne_u32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ne_u64"></a>

**v_cmpx_ne_u64**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_neq_f16"></a>

**v_cmpx_neq_f16**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_neq_f16_sdwa"></a>

**v_cmpx_neq_f16_sdwa**<br>
See v_cmpx_neq_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_neq_f32"></a>

**v_cmpx_neq_f32**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_neq_f32_sdwa"></a>

**v_cmpx_neq_f32_sdwa**<br>
See v_cmpx_neq_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_neq_f64"></a>

**v_cmpx_neq_f64**<br>
Set the per-lane condition code to 1 iff the first input is not equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nge_f16"></a>

**v_cmpx_nge_f16**<br>
Set the per-lane condition code to 1 iff the first input is not greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nge_f16_sdwa"></a>

**v_cmpx_nge_f16_sdwa**<br>
See v_cmpx_nge_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nge_f32"></a>

**v_cmpx_nge_f32**<br>
Set the per-lane condition code to 1 iff the first input is not greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nge_f32_sdwa"></a>

**v_cmpx_nge_f32_sdwa**<br>
See v_cmpx_nge_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nge_f64"></a>

**v_cmpx_nge_f64**<br>
Set the per-lane condition code to 1 iff the first input is not greater than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ngt_f16"></a>

**v_cmpx_ngt_f16**<br>
Set the per-lane condition code to 1 iff the first input is not greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ngt_f16_sdwa"></a>

**v_cmpx_ngt_f16_sdwa**<br>
See v_cmpx_ngt_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ngt_f32"></a>

**v_cmpx_ngt_f32**<br>
Set the per-lane condition code to 1 iff the first input is not greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ngt_f32_sdwa"></a>

**v_cmpx_ngt_f32_sdwa**<br>
See v_cmpx_ngt_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_ngt_f64"></a>

**v_cmpx_ngt_f64**<br>
Set the per-lane condition code to 1 iff the first input is not greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nle_f16"></a>

**v_cmpx_nle_f16**<br>
Set the per-lane condition code to 1 iff the first input is not less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nle_f16_sdwa"></a>

**v_cmpx_nle_f16_sdwa**<br>
See v_cmpx_nle_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nle_f32"></a>

**v_cmpx_nle_f32**<br>
Set the per-lane condition code to 1 iff the first input is not less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nle_f32_sdwa"></a>

**v_cmpx_nle_f32_sdwa**<br>
See v_cmpx_nle_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nle_f64"></a>

**v_cmpx_nle_f64**<br>
Set the per-lane condition code to 1 iff the first input is not less than or equal to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlg_f16"></a>

**v_cmpx_nlg_f16**<br>
Set the per-lane condition code to 1 iff the first input is not less than or greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlg_f16_sdwa"></a>

**v_cmpx_nlg_f16_sdwa**<br>
See v_cmpx_nlg_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlg_f32"></a>

**v_cmpx_nlg_f32**<br>
Set the per-lane condition code to 1 iff the first input is not less than or greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlg_f32_sdwa"></a>

**v_cmpx_nlg_f32_sdwa**<br>
See v_cmpx_nlg_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlg_f64"></a>

**v_cmpx_nlg_f64**<br>
Set the per-lane condition code to 1 iff the first input is not less than or greater than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlt_f16"></a>

**v_cmpx_nlt_f16**<br>
Set the per-lane condition code to 1 iff the first input is not less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlt_f16_sdwa"></a>

**v_cmpx_nlt_f16_sdwa**<br>
See v_cmpx_nlt_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlt_f32"></a>

**v_cmpx_nlt_f32**<br>
Set the per-lane condition code to 1 iff the first input is not less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlt_f32_sdwa"></a>

**v_cmpx_nlt_f32_sdwa**<br>
See v_cmpx_nlt_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_nlt_f64"></a>

**v_cmpx_nlt_f64**<br>
Set the per-lane condition code to 1 iff the first input is not less than the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_o_f16"></a>

**v_cmpx_o_f16**<br>
Set the per-lane condition code to 1 iff the first input is orderable to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_o_f16_sdwa"></a>

**v_cmpx_o_f16_sdwa**<br>
See v_cmpx_o_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_o_f32"></a>

**v_cmpx_o_f32**<br>
Set the per-lane condition code to 1 iff the first input is orderable to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_o_f32_sdwa"></a>

**v_cmpx_o_f32_sdwa**<br>
See v_cmpx_o_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_o_f64"></a>

**v_cmpx_o_f64**<br>
Set the per-lane condition code to 1 iff the first input is orderable to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_i16"></a>

**v_cmpx_t_i16**<br>
Set the per-lane condition code to 1. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_i16_sdwa"></a>

**v_cmpx_t_i16_sdwa**<br>
See v_cmpx_t_i16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_i32"></a>

**v_cmpx_t_i32**<br>
Set the per-lane condition code to 1. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_i32_sdwa"></a>

**v_cmpx_t_i32_sdwa**<br>
See v_cmpx_t_i32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_i64"></a>

**v_cmpx_t_i64**<br>
Set the per-lane condition code to 1. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_u16"></a>

**v_cmpx_t_u16**<br>
Set the per-lane condition code to 1. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_u16_sdwa"></a>

**v_cmpx_t_u16_sdwa**<br>
See v_cmpx_t_u16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_u32"></a>

**v_cmpx_t_u32**<br>
Set the per-lane condition code to 1. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_u32_sdwa"></a>

**v_cmpx_t_u32_sdwa**<br>
See v_cmpx_t_u32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_t_u64"></a>

**v_cmpx_t_u64**<br>
Set the per-lane condition code to 1. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_tru_f16"></a>

**v_cmpx_tru_f16**<br>
Set the per-lane condition code to 1. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_tru_f16_sdwa"></a>

**v_cmpx_tru_f16_sdwa**<br>
See v_cmpx_tru_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_tru_f32"></a>

**v_cmpx_tru_f32**<br>
Set the per-lane condition code to 1. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_tru_f32_sdwa"></a>

**v_cmpx_tru_f32_sdwa**<br>
See v_cmpx_tru_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_tru_f64"></a>

**v_cmpx_tru_f64**<br>
Set the per-lane condition code to 1. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_u_f16"></a>

**v_cmpx_u_f16**<br>
Set the per-lane condition code to 1 iff the first input is not orderable to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_u_f16_sdwa"></a>

**v_cmpx_u_f16_sdwa**<br>
See v_cmpx_u_f16.

<a id="amdgpu_synid_gfx950_op_v_cmpx_u_f32"></a>

**v_cmpx_u_f32**<br>
Set the per-lane condition code to 1 iff the first input is not orderable to the second input. Store the result into the EXEC mask and to VCC or a scalar register.

<a id="amdgpu_synid_gfx950_op_v_cmpx_u_f32_sdwa"></a>

**v_cmpx_u_f32_sdwa**<br>
See v_cmpx_u_f32.

<a id="amdgpu_synid_gfx950_op_v_cmpx_u_f64"></a>

**v_cmpx_u_f64**<br>
Set the per-lane condition code to 1 iff the first input is not orderable to the second input. Store the result into the EXEC mask and to VCC or a scalar register.
