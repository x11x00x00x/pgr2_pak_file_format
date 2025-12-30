# PAK File Format Documentation
## Project Gotham Racing 2 Vehicle Models

This document provides comprehensive information about the PAK file format used in Project Gotham Racing 2 for vehicle models.

---

## Table of Contents
1. [File Overview](#file-overview)
2. [File Formats](#file-formats)
3. [Chunk Structure](#chunk-structure)
4. [Vertex Data Format](#vertex-data-format)
5. [Normal Encoding](#normal-encoding)
6. [Texture Format](#texture-format)
7. [Material Format](#material-format)
8. [Mesh/Group Structure](#meshgroup-structure)
9. [Compression](#compression)
10. [File Extensions](#file-extensions)
11. [Chunk Reference](#chunk-reference)

---

## File Overview

PAK files are binary container formats used to store 3D vehicle models for Project Gotham Racing 2. They contain:
- Mesh geometry (vertices, indices, groups)
- Vertex buffer data (positions, normals, UVs)
- Texture data (DXT5 compressed)
- Material definitions
- Vehicle-specific information (wheel positions, scaling)

**File Extensions:**
- `.pak_hrd` - Hard body parts (exterior)
- `.pak_opn` - Open/convertible parts
- `.pak_sft` - Soft body parts (damageable)

All three extensions use the same format structure.

---

## File Formats

PAK files can use one of two header formats:

### INDX Format (Indexed)

**Header Structure:**
```
Offset  Size  Type    Description
0       4     char[4] Header: "INDX"
4       4     uint32  pakSize (total file size)
8       4     uint32  pakNumFiles (number of chunks)
12      ...   ...     Chunk table (12 bytes per chunk)
```

**Note:** The `4x2L` format in NoeBitStream means: skip 4 bytes (the header), then read 2 longs (uint32 values).

**Chunk Table Entry (12 bytes per chunk):**
```
Offset  Size  Type    Description
0       4     char[4] Chunk type (e.g., "MESH", "GPUD", "TEXT")
4       4     uint32  Chunk size (with compression flags in upper bits)
8       4     uint32  Chunk offset (stored value, add 12 to get absolute file offset)
```

**Note:** The `4s4x2L` format means: read 4 bytes as string (chunk type), skip 4 bytes (alignment), then read 2 longs (size and offset).

**Note:** The chunk offset stored in the table appears to be relative to the start of the file. In practice, the code adds 12 (0xC) to this value, which may be for compatibility or the offset may be stored relative to the chunk table start. The actual chunk data is at: `file_offset = stored_offset + 12`

**Compression Flags:**
- Bit 30 (0x40000000): Alignment flag (16-byte alignment if set, 4-byte otherwise)
- Bits 30-31 (0xC0000000): Compression flag (chunk is compressed if set)
- Bits 0-25 (0x3FFFFFF): Actual chunk size (mask off upper bits)

### MESH Format (Sequential)

**Header Structure:**
```
Offset  Size  Type    Description
0       4     char[4] Chunk type: "MESH"
4       4     uint32  Chunk size (with compression flags)
8       ...   ...     Chunk data
...     4     char[4] Next chunk type
...     4     uint32  Next chunk size
...     ...   ...     Next chunk data
...     ...   ...     (continues until "END" chunk)
```

**Note:** In the code, `read('4s')` returns a tuple, so `tr(*bs.read('4s'))` unpacks it. `read('4xL')` means skip 4 bytes then read 1 long, and `[0]` extracts the first (and only) element.

Chunks are stored sequentially, each with:
- 4-byte chunk type identifier
- 4-byte chunk size (with compression flags)
- Variable-length chunk data

The file ends with an "END" chunk (size 0).

---

## Chunk Structure

### Chunk Size Encoding

The chunk size field (4 bytes) encodes both size and flags:
- **Bits 0-25 (0x3FFFFFF)**: Actual data size
- **Bit 30 (0x40000000)**: Alignment flag (16-byte vs 4-byte)
- **Bits 30-31 (0xC0000000)**: Compression flag

To extract actual size: `actual_size = chunk_size & 0x3FFFFFF`
To check compression: `is_compressed = bool(chunk_size & 0xC0000000)`

### Compressed Chunks

If a chunk is compressed:
1. First 4 bytes: Uncompressed size (uint32)
2. Remaining bytes: zlib-compressed data (compression level 15, zsize = actual_size - 4)
3. Decompress using: `zobj = zlib.decompressobj(15); decompressed = zobj.decompress(compressed_buf)`
4. The compressed data buffer size is: `zsize = (chunk_size & 0x3ffffff) - 4`

**Note:** In the Noesis plugin implementation, for uncompressed chunks, the code reads `c[0]` bytes directly (line 68). This suggests that uncompressed chunks may not have alignment flags set, or the size field is stored without flags for uncompressed chunks. However, for consistency and correctness when implementing your own parser, it's recommended to always mask the size: `actual_size = chunk_size & 0x3FFFFFF` before reading chunk data.

---

## Vertex Data Format

Vertices are stored in the **GPUD** chunk with a fixed 14-byte stride.

### Vertex Structure (14 bytes)

```
Offset  Size  Type      Description
0       2     int16     Position X (scaled)
2       2     int16     Position Y (scaled)
4       2     int16     Position Z (scaled)
6       4     uint32    Normal (packed, see Normal Encoding)
10      2     int16     UV U coordinate
12      2     int16     UV V coordinate
```

### Position Encoding

Positions are stored as signed 16-bit integers (shorts) and converted to floats:
- **X**: `float_x = short_x / (-32.0 * scaleX)` (X-axis is flipped with negative scale)
- **Y**: `float_y = short_y / (32.0 * scaleY)`
- **Z**: `float_z = short_z / (32.0 * scaleY)`

The scale factors come from the INFO chunk. The base factor is 32.0, multiplied by INFO chunk scale values.

**Note:** In the Noesis plugin, positions are read using `rapi.immVertex3s(vb, val*stride)` which reads 3 shorts and converts them to floats using the scale transform vector: `(-factor*info.scaleX, factor*info.scaleY, factor*info.scaleY)` where factor=32.

**Range:** -32768 to 32767 (signed short range)

### UV Coordinate Encoding

UV coordinates are stored as signed 16-bit integers:
- **U**: `float_u = short_u * (100.0 / 0xFFFF)`
- **V**: `float_v = short_v * (100.0 / 0xFFFF)`

**Range:** Typically 0 to 32767 for [0, 1] UV range

### Vertex Buffer Layout

The GPUD chunk structure:
1. **First 4 bytes**: Vertex buffer offset within GPUD (uint32)
   - If offset > 1000 or >= GPUD size, assume vertex buffer starts at offset 0
   - Otherwise, vertex buffer starts at: `4 + vb_offset`
2. **Vertex buffer**: Array of 14-byte vertices
3. **Texture data**: DXT5 compressed textures follow the vertex buffer

**Access Pattern:**
- Position: `vb[vertex_index * 14 + 0:vertex_index * 14 + 6]`
- Normal: `vb[vertex_index * 14 + 6:vertex_index * 14 + 10]`
- UV: `vb[vertex_index * 14 + 10:vertex_index * 14 + 14]`

---

## Normal Encoding

Normals are packed into a single 32-bit unsigned integer using bit fields.

### Bit Layout

```
Bits    Field  Description
0-10    X      Normal X component (11 bits)
11-21   Y      Normal Y component (11 bits)
22-31   Z      Normal Z component (10 bits)
```

### Decoding Algorithm

```python
# Extract bit fields
pnx = (normal_packed >> 0) & 0x7FF   # Bits 0-10
pny = (normal_packed >> 11) & 0x7FF  # Bits 11-21
pnz = (normal_packed >> 22) & 0x3FF  # Bits 22-31

# Convert from signed offset
pnx = pnx - 1024
pny = pny - 1024
pnz = pnz - 512

# Handle negative values
if pnx < 0: pnx += 2047
if pny < 0: pny += 2047
if pnz < 0: pnz += 1023

# Normalize to [0, 1]
pnx /= 2047
pny /= 2047
pnz /= 1023

# Convert to [-1, 1] range
nx = 2 * pnx - 1
ny = 2 * pny - 1
nz = 2 * pnz - 1
```

### Encoding Algorithm

```python
# Convert from [-1, 1] to [0, 1]
pnx = (nx + 1.0) / 2.0 * 2047.0
pny = (ny + 1.0) / 2.0 * 2047.0
pnz = (nz + 1.0) / 2.0 * 1023.0

# Clamp to bit ranges
pnx = max(0, min(0x7FF, int(round(pnx))))
pny = max(0, min(0x7FF, int(round(pny))))
pnz = max(0, min(0x3FF, int(round(pnz))))

# Pack into 32-bit integer
packed = pnx | (pny << 11) | (pnz << 22)
```

**Precision:**
- X, Y: 11 bits each (2048 possible values)
- Z: 10 bits (1024 possible values)
- Total: 32 bits

---

## Texture Format

Textures are stored in the **GPUD** chunk after the vertex buffer, and referenced in the **TEXT** chunk.

### Texture Data

- **Format**: DXT5 (BC3) compressed
- **Location**: GPUD chunk, offset specified in TEXT chunk
- **Decoding**: Use DXT5/BC3 decompression algorithm
- **Alpha Channel Processing**: After decompression, alpha values are modified:
  - If alpha != 0: Set to 0xFF (fully opaque)
  - If alpha == 0: Set to 0 (fully transparent)
  - This converts alpha from a range to a binary mask

### TEXT Chunk Structure

```
Offset  Size  Type      Description
0       4     uint32    Texture count
4       32    char[32]  Texture name (null-terminated, padded to 32 bytes)
36      2     uint16    Format (usually 0, ignored - always DXT5)
38      2     uint16    Size encoding (width/height as powers of 2)
40      4     uint32    Offset in GPUD chunk
44      ...   ...       (repeat for each texture, 40 bytes per texture entry)
```

**Texture Entry Size:** 40 bytes per texture (32 + 2 + 2 + 4)

**Size Encoding:**
- Bits 0-3: Height = 2^(bits 0-3)
- Bits 4-7: Width = 2^(bits 4-7)

Example: `size_val = 0x88` means width=2^8=256, height=2^8=256

**Texture Entry Size:** 40 bytes per texture

---

## Material Format

Materials are defined in the **MAT** chunk.

### MAT Chunk Structure

```
Offset  Size  Type      Description
0       4     uint32    Material count
4       2     int16     Texture ID (index into TEXT chunk, -1 = no texture)
6       2     uint16    maybeColor (unknown purpose)
8       2     uint16    flags1 (material flags)
10      1     uint8     flags2 (material flags)
11      1     uint8     const1C (constant value, usually 0x1C)
12      ...   ...       (repeat for each material, 8 bytes per material)
...     4     uint32    Unknown count (unkcount, read after all materials)
...     4*N   uint32    Unknown data (N entries of uint32, skipped via seek)
...     8     int16[4]  MP values (mp1, mp2, mp3, mp4 - 4 int16 values)
```

**Material Entry Size:** 8 bytes per material (2 + 2 + 2 + 1 + 1)

**Note:** The material entries are followed by: 4 bytes (unkcount), then `unkcount * 4` bytes are skipped, then 8 bytes for MP values (4 int16 values).

**Material Flags:**
- `flags1 & 4`: Colored material flag - When set, material receives special handling:
  - Material name gets "colored_" prefix
  - Material color is set to cyan (0.0, 1.0, 1.0, 100/255)
  - Used for special rendering effects
- `flags2`: Additional material flags (uint8)
- Other flags: Unknown purposes

**Material Types (from sub entries):**
- Type 1: Not scratches, wheels, or interior
- Type 2: Unknown purpose
- Type 4: Everything but interior (most common for body parts)
- Type 8: Numberplates and badges

**const1C Field:**
- Usually set to 0x1C (28 decimal), but can be 0
- Purpose unknown, appears to be a constant value

**MAT Chunk Trailer:**
After all material entries:
- 4 bytes: Unknown count (uint32)
- 4*N bytes: Unknown data array (N entries of uint32)
- 8 bytes: MP values (4 int16 values: mp1, mp2, mp3, mp4)

---

## Mesh/Group Structure

The **MESH** chunk contains hierarchical group structures representing the 3D model.

### Group Structure

```
Offset  Size  Type      Description
0       4     int32     parentSize (0 = use chunk size)
4       4     int32     childSize (0 = use parentSize)
8       2     uint16    ggUnk1 (unknown, possibly related to damage parts)
10      2     uint16    ggNumV (number of vertices)
12      16    float[4]  Position (x, y, z, padding - 4 floats, uses first 3)
28      12    float[3]  Scale (x, y, z - 3 floats)
40      2     uint16    ggSubsPerLOD (sub-entries per LOD)
42      2     uint16    ggNumF (number of faces/indices)
44      2     uint16    ggUnk3 (unknown)
46      2     uint16    ggFlags (group flags)
48      4     uint32    ggExtVbuffO (VBO offset in GPUD, 0xFFFFFFFF = none)
52      ...   uint16[]  Index buffer (2 * (ggNumF + (ggNumF % 2)) bytes, only if ggNumF > 0)
...     ...   ...       Sub entries (8 bytes each: matId, type, startIdx, count - only if ggExtVbuffO != 0xFFFFFFFF)
...     ...   ...       Group name (variable length, null-terminated, padded to alignment)
...     ...   ...       Child groups (if childSize != 0)
```

**Fixed Header Size:** 52 bytes (from offset 0 to offset 52)

**Size Calculation:**
- `zzsize = childSize or parentSize or mysize`
- Used to determine how much data belongs to this group

**ggUnk1 Field:**
- Unknown purpose
- May be related to damage parts (value 3125 has been observed with "no damage part" comment in code)

**ggUnk3 and ggFlags:**
- Unknown purposes, but preserved in file structure

### Index Buffer

- **Format**: Array of uint16 (unsigned shorts)
- **Size**: `2 * (ggNumF + (ggNumF % 2))` bytes (padded to even number of indices)
- **Primitive Type**: Triangle strips
- **Endianness**: Little-endian

### Sub Entries

Sub entries define material assignments for parts of the mesh:

```
Offset  Size  Type      Description
0       2     int16     matId (material ID, index into MAT chunk)
2       2     uint16    type (sub-entry type flag: 1, 2, 4, or 8)
4       2     uint16    startIdx (start index in index buffer)
6       2     uint16    count (number of indices)
```

**Sub Entry Size:** 8 bytes per sub entry

**Parsing Logic:** Sub entries are read in a loop until `fff` (initially `ggNumF`) reaches 0. Each sub entry's `count` is subtracted from `fff`. The loop continues while `fff > 0`.

**Sub Entry Parsing:**
- Sub entries are only present if `ggExtVbuffO != 0xFFFFFFFF`
- Sub entries are parsed until all faces are accounted for:
  - Start with `remaining_faces = ggNumF`
  - For each sub entry: `remaining_faces -= sub['count']`
  - Continue until `remaining_faces <= 0`
- Only the first `ggSubsPerLOD` sub entries are used per LOD level
- Sub entries define ranges in the index buffer with specific material assignments

### Group Name

- Variable length, null-terminated string
- **Alignment**: Determined by `PAKFLAG_ALIGN16` flag from MESH chunk header
  - If `MESH chunk_size & 0x40000000`: 16-byte alignment
  - Otherwise: 4-byte alignment
- Padding bytes are skipped before reading the name
- Used to identify parts:
  - "FL", "FR", "BL", "BR": Wheel groups (Front Left, Front Right, Back Left, Back Right)
  - "WIN": Window/glass groups
  - Other names identify various body parts and components
- Groups can also be identified by containing wheel identifiers (e.g., "TFL", "AFL", "BFL", "DFL" for front left variants)

### Child Groups

If `childSize != 0`, child groups follow the parent group. Child groups are parsed recursively with the same structure.

### LOD (Level of Detail)

Groups can represent different LODs. The `ggSubsPerLOD` field indicates how many sub-entries belong to each LOD level.

**LOD Structure:**
- Multiple LODs can share the same vertex buffer
- Each LOD uses a subset of sub-entries
- Lower LODs use fewer sub-entries (less detail)
- Higher LODs use more sub-entries (more detail)

---

## Compression

### Chunk Compression

Chunks can be individually compressed using zlib:
- **Compression Level**: 15 (maximum compression)
- **Format**: 
  1. 4-byte uncompressed size header (uint32, little-endian)
  2. zlib-compressed data (remaining bytes)
- **Detection**: Check if `chunk_size & 0xC0000000` is set
- **Compression Flag**: Bits 30-31 (0xC0000000) indicate compression
- **Alignment Flag**: Bit 30 (0x40000000) indicates 16-byte alignment when set

**Important Notes:**
- The alignment flag (0x40000000) and compression flag (0xC0000000) share bit 30
- If compression is set, bit 30 is also set as part of the compression flag
- Actual size is always extracted with: `actual_size = chunk_size & 0x3FFFFFF`

### Decompression

```python
import zlib

# Read compressed chunk
uncompressed_size = struct.unpack('<I', data[offset:offset+4])[0]
compressed_data = data[offset+4:offset+compressed_size]
zobj = zlib.decompressobj(15)
decompressed = zobj.decompress(compressed_data)
```

### Compression Considerations

- Compressed chunks cannot be easily resized in-place
- When modifying compressed chunks, must:
  1. Decompress
  2. Modify
  3. Recompress
  4. Update size in chunk table (if INDX format)
  5. Ensure new size fits in original space (or handle size changes)

---

## File Extensions

### .pak_hrd (Hard)
- Exterior body parts
- Non-damageable components
- Main vehicle body

### .pak_opn (Open)
- Convertible/targa top parts
- Removable roof components
- Open-top variants

### .pak_sft (Soft)
- Damageable body parts
- Deformable components
- Crash damage meshes

All three use identical format structure - the extension is semantic only.

---

## Chunk Reference

### Required Chunks

1. **MESH** - Mesh geometry and group hierarchy
2. **GPUD** - Vertex buffer and texture data
3. **TEXT** - Texture definitions and metadata
4. **MAT** - Material definitions
5. **VB** - Vertex buffer offset (4 bytes: uint32, offset in GPUD chunk)
6. **INFO** - Vehicle information (wheel positions, scaling)

### Chunk Order (MESH format)

Typical order:
1. MESH
2. GPUD
3. TEXT
4. MAT
5. VB
6. INFO
7. END

### INFO Chunk Structure

```
Offset  Size  Type      Description
0       4     float     whlRearSide (rear wheel side position)
4       4     float     whlFrontSide (front wheel side position)
8       4     float     whlFront (front wheel forward position)
12      4     float     whlRear (rear wheel forward position)
16      4     float     scaleX (X-axis scale factor)
20      4     float     scaleY (Y-axis scale factor)
```

**Total Size:** 24 bytes

### VB Chunk Structure

```
Offset  Size  Type      Description
0       4     uint32    Vertex buffer offset in GPUD chunk
```

**Total Size:** 4 bytes

---

## Special Features

### Wheel Transformations

Groups ending with "FL", "FR", "BL", "BR" (Front Left, Front Right, Back Left, Back Right) receive special transformations based on INFO chunk values. Wheel groups can also be identified by containing these identifiers (e.g., "TFL", "AFL", "BFL", "DFL" for front left variants).

**Transform Calculations:**
```python
factor = 32  # Default scale factor

scaleX = factor/10 * info.scaleX  # Used for wheel offset calculations
scaleY = factor/10 * info.scaleY  # Used for wheel offset calculations
scale = NoeVec3((-factor*info.scaleX, factor*info.scaleY, factor*info.scaleY))  # Used for position scaling

vecFL = NoeVec3((info.whlFrontSide*scaleX, 0, info.whlFront*scaleY))
vecFR = NoeVec3((-info.whlFrontSide*scaleX, 0, info.whlFront*scaleY))
vecBL = NoeVec3((info.whlRearSide*scaleX, 0, info.whlRear*scaleY))
vecBR = NoeVec3((-info.whlRearSide*scaleX, 0, info.whlRear*scaleY))
```

**Wheel Transform Application:**
- Wheel groups receive position offset based on their identifier (FL/FR/BL/BR)
- X-axis is flipped (negative scale) for all groups
- Wheel groups also receive the specific wheel offset vector
- Non-wheel groups use the scale transform without offset

**Coordinate System:**
- The X-axis is flipped globally via MAT43 transform (multiplied by -1)
- This is applied before wheel-specific transforms

### Glass Materials

Groups named "WIN" (windows) use special glass material handling:
- Material name: "glass0"
- Texture: 2x2 dummy texture with alpha value 0x70
- Diffuse color: (1.0, 1.0, 1.0, 100/255) - white with transparency
- Material flags: `NMATFLAG_TWOSIDED | NMATFLAG_SORT01`
  - Two-sided rendering (visible from both sides)
  - Sort flag for proper transparency rendering
- Applied automatically to groups with name "WIN"

### Triangle Strip Flipping

For wheel groups, triangle strips are flipped to correct winding order:
- **If count is odd**: Reverse the entire strip
  - `values[begIndex:endIndex] = values[begIndex:endIndex][::-1]`
- **If count is even**: Repeat the first element at the beginning
  - `values.insert(begIndex, values[begIndex])`
- This ensures proper face culling for wheel geometry

### Colored Materials

Materials with `flags1 & 4` set receive special "colored" variant:
- All materials (regardless of flags) get a "colored_" variant created after initial material list
- Colored variants are created by duplicating each original material with "colored_" prefix
- Diffuse color set to cyan: (0.0, 1.0, 1.0, 100/255)
- Original material flags are preserved
- The "colored_" materials are appended to the material list after all original materials (excluding the last material, which is the glass material)
- During rendering, if `mbFlags1 & 4` is set, the "colored_" variant is used instead of the original

---

## Data Types Reference

### Endianness
All multi-byte values are **little-endian**.

### Common Types
- `char[4]`: 4-byte ASCII string (null-padded)
- `uint8`: Unsigned 8-bit integer
- `uint16`: Unsigned 16-bit integer (little-endian)
- `int16`: Signed 16-bit integer (little-endian)
- `uint32`: Unsigned 32-bit integer (little-endian)
- `int32`: Signed 32-bit integer (little-endian)
- `float`: 32-bit IEEE 754 floating point (little-endian)

---

## Implementation Notes

### Vertex Buffer Access

When accessing vertex data:
- Ensure `vertex_index * stride + 14 <= vertex_buffer_size`
- The maximum valid index is: `(buffer_size - stride) / stride`
- Always check bounds before accessing
- Access pattern:
  ```python
  vertex_offset = vb_start + vertex_index * stride
  position = vb[vertex_offset:vertex_offset+6]  # 3 shorts
  normal = vb[vertex_offset+6:vertex_offset+10]  # 1 uint32
  uv = vb[vertex_offset+10:vertex_offset+14]  # 2 shorts
  ```
- The vertex buffer is shared across all groups in a LOD
- The VB chunk provides the base offset within GPUD chunk: `vbOffset = int.from_bytes(vbData, byteorder='little')`
- Each group has a `ggExtVbuffO` (modl.vbo) offset that specifies where its vertices start within the shared buffer
- Final vertex buffer access: `vb = gpuData[vbOffset + modl.vbo:]` then `vb[vertex_index * stride]`
- The vertex buffer is extracted as a slice from GPUD data starting at `vbOffset + modl.vbo`

### Coordinate System

**Transform Pipeline:**
1. **MAT43 Transform**: X-axis is flipped (multiplied by -1)
   - Applied globally to all groups
   - Matrix: `MAT43[0] = -MAT43[0]`
2. **Scale Transform**: Applied based on INFO chunk values
   - Scale vector: `(-factor*info.scaleX, factor*info.scaleY, factor*info.scaleY)` where factor=32
   - This is different from the scaleX/scaleY variables used for wheel offsets (which use factor/10)
3. **Wheel Offset**: Applied only to wheel groups
   - Offset vectors calculated from INFO chunk wheel positions
   - Applied after scale transform

### Rendering Pipeline

**Group Rendering Order:**
1. Parse group hierarchy recursively
2. For each group with vertices:
   - Apply transforms (MAT43, scale, wheel offset if applicable)
   - Read index buffer for this group
   - For each sub-entry:
     - Get material ID and type
     - Extract index range (startIdx to startIdx+count)
     - Render triangle strip with material
     - Apply triangle strip flipping for wheels
3. Process child groups after parent
4. Groups with 0 vertices are rendered as single points at group position

### Material Binding

- Material ID from sub-entry indexes into MAT chunk
- Material's texture ID indexes into TEXT chunk
- Texture ID of -1 indicates no texture (renders as "NOTEXTURE" material)
- Colored materials (flags1 & 4) get "colored_" prefix and cyan color
- Glass materials ("WIN" groups) always use "glass0" material regardless of material ID

### Index Buffer

- Indices are 16-bit unsigned shorts
- Maximum vertex index: 65535
- Triangle strips use degenerate triangles for connectivity

### Texture Offsets

- Texture offsets in TEXT chunk are relative to start of GPUD chunk
- Textures are stored sequentially after vertex buffer
- Each texture must be aligned appropriately for DXT5 format

### Alignment

- **16-byte Alignment**: If `MESH chunk_size & 0x40000000` is set, group names use 16-byte alignment
- **4-byte Alignment**: Default alignment for group names
- **Index Buffer Padding**: Always padded to even number of indices (ensures 4-byte alignment)
- **Group Name Padding**: Calculated as `padding = (curr_size % PAKFLAG_ALIGN16)`
  - Padding bytes are skipped before reading the name
- **Vertex Buffer**: No explicit alignment requirement, but typically aligned naturally

---

## Tools and Utilities

### Available Tools

1. **pak_browser_gui.py** - GUI tool to browse PAK file structure
2. **modify_vectors.py** - Script to modify vertex positions in-place
3. **pak_to_obj_converter.py** - Convert PAK to OBJ format
4. **obj_to_pak_converter.py** - Convert OBJ to PAK format

### Noesis Plugin

The Noesis plugin (`fmt_pgr2_cars.py`) provides:
- Import: Load PAK files into Noesis
- Export: Save models as PAK files
- Support for all three file extensions

---

## Advanced Topics

### Group Hierarchy Parsing

Groups form a hierarchical tree structure:
- Parent groups contain child groups
- `parentSize` and `childSize` determine group boundaries
- If `parentSize == 0`: Use chunk size
- If `childSize == 0`: Use `parentSize`
- Child groups are parsed recursively within remaining size: `remaining_size = parentSize - childSize`
- Each group's `sizeof` is calculated and subtracted from remaining size
- Parsing continues until remaining size reaches 0

### Vertex Buffer Sharing

- All groups in a LOD share the same vertex buffer (GPUD chunk)
- Each group's `ggExtVbuffO` is an offset within the shared buffer
- This allows efficient memory usage by sharing vertices across groups
- Indices reference vertices in the shared buffer, not per-group buffers

### Texture Decompression

Textures use DXT5 (BC3) compression:
- Each 4x4 pixel block is 16 bytes (8 bytes alpha + 8 bytes color)
- Texture dimensions must be powers of 2
- Decompression algorithm: Standard DXT5/BC3 algorithm
- After decompression, alpha channel may be modified (values != 0 become 0xFF)
- Textures are stored sequentially in GPUD chunk after vertex buffer

### Material System

**Material Resolution:**
1. Sub-entry provides `matId` (material index)
2. Look up material in MAT chunk: `material = mat_chunk[matId]`
3. Get texture ID: `texId = material.texId`
4. If `texId < 0`: Use "NOTEXTURE" material
5. Otherwise, look up texture in TEXT chunk: `texture = text_chunk[texId]`
6. Apply material flags for special rendering (colored materials, etc.)

**Special Material Cases:**
- "WIN" groups: Always use "glass0" material, ignore matId
- Negative texId: "NOTEXTURE" material (no texture binding)
- flags1 & 4: "colored_" variant with cyan color

## References

- Project Gotham Racing 2 (Xbox, 2003)
- Noesis 3D Model Format Plugin API
- DXT5/BC3 Texture Compression Specification
- zlib Compression Library
- Reverse engineering based on Noesis plugin: `fmt_pgr2_cars.py`

---

## Revision History

- **2024**: Initial documentation compiled from reverse engineering efforts
- Based on analysis of existing PAK files and Noesis plugin code

---

*This documentation is based on reverse engineering of the PAK file format. Some fields may have unknown purposes and are marked as such.*
