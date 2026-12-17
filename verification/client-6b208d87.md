# Client build 6b208d87 verification

Verified against the local game on December 17, 2026 (steam.inf VersionDate Dec 16 2026, PatchVersion 1.42.0.2, ClientVersion 2000955), using the Perception MCP endpoint http://127.0.0.1:50755/mcp. All runtime checks were read-only. No callbacks, hooks, target allocations or target writes were performed.

## Consumer migration

None. The manifest keeps schema_version 3 / midnight-build-data-v3 and the pinned extraction/private-layout rules. The callgate block is unchanged apart from `fsn_rva` (primary_slots stays 212, FSN stays at index 36). The single-file consumer does not need rebuilding.

## Binary identities

- client.dll: PE timestamp 0x6b208d87, SizeOfImage 0x2996000 (unchanged), disk SHA256 edbc26e5cc465fd161cd5cd6f83c2ad2e6b549adc82b198431d2df671108c1df.
- materialsystem2.dll: PE timestamp 0x6b208c75 (was 0x6afcfdd8), SizeOfImage 0x1a6000 (was 0x186000, +0x20000), disk SHA256 52af7bda08a78abe895e918973a25f4b9e96a79717c284947ee1977615363765. Both modules were rebuilt in this update.

## What moved: client

The 6b171503 client (kept on disk, with the manifest that matched it) was used as the reference image. Code moved by different amounts per region: 49 of the 82 client spans by +0x1370, 12 by +0x9b0, 3 by +0x20 (private_material thunks 13 and 14 and the world-gloves spawn function, material_retire 6), and 18 are at the same RVA. 8 of the 20 signature patterns are at the same addresses and 12 shifted; every pattern keeps its hit count.

## Client span verification

All 82 client spans were matched to the new image by hashing the instruction stream with rel32 branch and RIP-relative operands zeroed, then taking the new raw SHA256 at the matched RVA. No span was removed, shortened or changed in content.

- 67 matched uniquely by operand-masked hash.
- 7 pulse_client spans (3, 4, 7 at +0x1370; 11, 12, 14, 16 at +0x9b0) match after masking except for jump-table entries and table displacements; every residual byte is a 32-bit RVA that moved by exactly the function's delta.
- 4 spans (glove_tint 5, material_retire 17 and 28, pulse_client 8) matched at exactly one neighbouring delta with no residual bytes.
- private_material 2 has an identical twin function (0x14cca10 and 0x14ccdd0); the entry at the neighbour delta (0x14cb6a0 + 0x1370 = 0x14cca10) was chosen.
- material_retire 0 is the 3-byte `ret 0` no-op, still at 0x225f30 with identical bytes, and is the target of both unserialize slots.
- private_material 13 and 14 are 20-byte virtual-call thunks outside the unwind table, matched by masked byte pattern. Their positions are preserved by hit order (8 and 10 hits, indices 0 and 1) and they moved +0x20 to 0xc2cff0 and 0xc2d050, still loading the import-area global (0x1aaf948, unchanged). Note: a raw-bytes comparison at the old address wrongly looks identical for thunk 14, because a neighbouring thunk now sits there; the pattern-order match is the correct one.

## Client data

Globals were located by matching RIP-relative reference sets between the two builds and verifying each referencing instruction (opcode bytes with the RIP displacement masked, displacement landing on the candidate). The writable globals moved -0x20 and verified at every reference:

- required_zero_global 0x26fb3d8 -> 0x26fb3b8 (3/3); material_cache_manager 0x26fb4b0 -> 0x26fb490 (5/5); econ_system 0x25eddd8 -> 0x25eddb8 (127/127).
- resource_global 0x2796b70 -> 0x2796b50 (225/225); manager_global 0x2796b78 -> 0x2796b58 (3013/3013); material_interface_global 0x2796b88 -> 0x2796b68 (98/98).
- Unchanged: resource import slot 0x1aaf9b8 (4221/4221; still tier0.dll `?Purge@CBufferString@@QEAAXH@Z`), callgate interface global 0x2558600 (1/1), callgate table 0x1c62980 (1/1).
- Glove component tables: world 0x1c89028 -> 0x1c89038 (+0x10); addon 0x1d09df8 -> 0x1d09e68 (+0x70). Entry 0 shifted by the local code delta (+0x20 and +0x1370), slot +8 is still the submission helper (0x95a6a0, unchanged), and both tables fully verify their code references.
- Unserialize slots: low 0x1c88870 -> 0x1c88880 (+0x10, with the world table); high 0x1d09640 -> 0x1d096b0 (+0x70, with the addon table, keeping the -0x7b8 offset). Both still point at the no-op at 0x225f30.
- Callgate FrameStageNotify 0xb67ea0 -> 0xb67ed0 (table index 36, unique hit). The charm signature is unchanged at 0x7ffb70.

Byte checks that moved with their functions: submit_capture_cmp -> 0x14d0e68 (bytes 803d49a5220100, new RIP displacement), float3_jump_entry -> 0x14e04f0 (entry now 0x14e03ef), addon_table_lea -> 0x10d6ec1 (bytes unchanged).

## Material system

The .text of materialsystem2.dll is largely unchanged, but .rdata grew from 0x50682 to 0x705cc bytes and .data moved from 0x147000 to 0x167000, so table displacements and several data RVAs changed.

- Code spans: 6 of the 14 spans are raw-identical at the same RVA. 7 match by operand-masked hash at the same RVA but with new raw hashes (spans 1, 2, 3, 4, 9, 11 and the 6424-byte span 6, whose instruction stream is identical and whose only differences are table displacements: +0x40 on the output table offset and +0x20000 on a data-array offset). Span 13 (124 bytes, not a function start) matched uniquely by masked bytes at 0xe1c18 (+0x290), inside a function that moved by the same +0x290 with the same inner offset. Spans 7 and 8 (which have eight identical twins) were assigned from the descriptors' handler pointers rather than by neighbour position (see below).
- Interface table 0x12d920 -> 0x14d830 (unique match over 192 bytes, 57 entries). Output table 0x129ad0 -> 0x1499e0 (+0x1ff10; 63 entries, 58 identical and 5 pointing into data that moved by the same amounts).
- Expression names: sin/cos/frac 0xfa2f8/0xfa2fc/0xfa304 -> 0xfa338/0xfa33c/0xfa344 (+0x40); time 0xfa3ac -> 0xfa3ec (+0x40); float2 0x12a214 -> 0x14a124 (+0x1ff10).
- Expression descriptors moved +0x40 to 0xf9d80, 0xf9d98, 0xf9dc8, 0xf9ff0, 0xfa008. Each was located through its name pointer and checked for the exact structure the consumer validates (name pointer, arity 1/1/1/2/0, constant flag 1/1/1/1/0, handler pointer). The handlers are the spans 7-11 at 0x99f30, 0x99fd0, 0x9a110, 0x9b600 and 0x9b630, which confirms the span 7/8 assignment.

## Host validation

The candidate passed all 24 release checks on the first run: production startup; all 51 live schema fields; native targets and live private-layout extraction; color targets; all five groups of code hashes (96 spans, including the 14 material spans); glove tint, retirement and private-material guards; pulse interface, float3 converter and five expression descriptors; econ paint map (1,487 entries); both glove component tables and submission slots; manager slot; UpdateSkin wrappers (0x81fa40 / 0x81fa90, unchanged, no harness edit needed); HUD addon/removal linkage; charm address; callgate shadow layout (212 slots, index 36).

The dump files at this commit (offsets.json, client_dll.json, info.json build 14202) were already refreshed upstream and were the ones used for the 51-field schema check. GUI/rendering, persistent scheduling and in-game cosmetic application were not executed by this read-only verification. The MCP process reference and session were released.
