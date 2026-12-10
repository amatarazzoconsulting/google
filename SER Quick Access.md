Below is a consolidated **SER Quick Access Card** covering the proposed bytecode instruction groups, opcode IDs, operand types, register references, and encoding rules. It is structured as a compact reference for writing SER assembly, building the assembler, and implementing the VM decoder.

The opcode assignments below establish a consistent proposed registry. They should be treated as the SER instruction-set baseline until formally frozen in the bytecode specification.

# SER Quick Access Card

**SER Bytecode · SER VM · SER Experience Runtime**

Version: Opcode Registry Draft 1.0

---

## 1. Instruction format

Every instruction begins with a two-byte opcode header:

| Byte    | Meaning                                        |
| ------- | ---------------------------------------------- |
| Byte 0  | Instruction group ID                           |
| Byte 1  | Operation ID                                   |
| Byte 2+ | Operands, in the order specified by the opcode |

```
[GROUP][OPCODE][OPERAND 1][OPERAND 2]...
```

This gives 16 instruction groups, each with up to 256 operations.

Instruction length:

```
LENGTH = 2 + SUM(encoded operand lengths)
```

Operands are decoded according to the opcode definition. They are not self-describing or guessed at runtime.

## 2. Operand reference

| Code | Operand                              | Encoding                |
| ---- | ------------------------------------ | ----------------------- |
| R    | General register                     | U8 register ID          |
| F    | Floating-point register              | U8 register ID          |
| V    | Vector register                      | U8 register ID          |
| O    | Object register                      | U8 register ID          |
| S    | Local/stack slot                     | ULEB128 slot ID         |
| K    | Constant-pool index                  | ULEB128 index           |
| U    | Unsigned integer                     | ULEB128                 |
| I    | Signed integer                       | SLEB128                 |
| B    | Boolean                              | U8: 0 or 1              |
| T    | Type ID                              | ULEB128                 |
| H    | Object/resource handle               | ULEB128                 |
| C    | Container ID                         | ULEB128                 |
| P    | Property ID                          | ULEB128                 |
| M    | Motion-segment ID                    | ULEB128                 |
| A    | Asset ID                             | ULEB128                 |
| J    | Joint/bone ID                        | ULEB128                 |
| Q    | Quaternion/vector constant reference | ULEB128                 |
| X    | Relative branch offset               | SLEB128                 |
| N    | Element count                        | ULEB128                 |
| L    | Length-delimited data                | ULEB128 length + bytes  |
| W    | Fixed-width immediate                | Width defined by opcode |
| G    | Event/channel ID                     | ULEB128                 |
| E    | Expression ID                        | ULEB128                 |

**Register conventions**

- R0–R15: integer/general-purpose registers.
- F0–F15: floating-point registers.
- V0–V15: vector registers.
- O0–O15: object/handle registers.
- IP: instruction pointer.
- SP: stack pointer.
- FP: frame pointer.
- FLAGS: comparison and execution flags.

Register IDs are one byte. Local and stack slots use ULEB128, allowing compact references without embedding textual variable names.

## 3. Instruction groups and opcode registry

Each group has a numeric ID. Operation IDs are hexadecimal.

### 00 — DATA

| Opcode | Instruction  | Operands |
| ------ | ------------ | -------- |
| 00     | NOP          | —        |
| 01     | MOV          | R,R      |
| 02     | LOAD_CONST   | R,K      |
| 03     | LOAD_IMM     | R,U      |
| 04     | LOAD_SIGNED  | R,I      |
| 05     | LOAD_SLOT    | R,S      |
| 06     | STORE_SLOT   | S,R      |
| 07     | LOAD_TYPE    | R,T      |
| 08     | LOAD_OBJECT  | O,H      |
| 09     | LOAD_ASSET   | O,A      |
| 0A     | LOAD_BUFFER  | R,H      |
| 0B     | STORE_BUFFER | H,R      |
| 0C     | COPY         | R,R,N    |
| 0D     | CLEAR        | R        |
| 0E     | SWAP         | R,R      |
| 0F     | TYPE_CAST    | R,R,T    |

### 01 — MATH

| Opcode | Instruction | Operands |
| ------ | ----------- | -------- |
| 00     | ADD         | R,R,R    |
| 01     | SUB         | R,R,R    |
| 02     | MUL         | R,R,R    |
| 03     | DIV         | R,R,R    |
| 04     | MOD         | R,R,R    |
| 05     | NEG         | R,R      |
| 06     | ABS         | R,R      |
| 07     | MIN         | R,R,R    |
| 08     | MAX         | R,R,R    |
| 09     | POW         | R,R,R    |
| 0A     | SQRT        | R,R      |
| 0B     | SIN         | F,F      |
| 0C     | COS         | F,F      |
| 0D     | TAN         | F,F      |
| 0E     | FLOOR       | F,F      |
| 0F     | CEIL        | F,F      |

### 02 — LOGIC AND COMPARISON

| Opcode | Instruction | Operands |
| ------ | ----------- | -------- |
| 00     | AND         | R,R,R    |
| 01     | OR          | R,R,R    |
| 02     | XOR         | R,R,R    |
| 03     | NOT         | R,R      |
| 04     | SHL         | R,R,U    |
| 05     | SHR         | R,R,U    |
| 06     | EQ          | R,R,R    |
| 07     | NE          | R,R,R    |
| 08     | LT          | R,R,R    |
| 09     | LE          | R,R,R    |
| 0A     | GT          | R,R,R    |
| 0B     | GE          | R,R,R    |
| 0C     | CMP         | R,R      |
| 0D     | TEST        | R,U      |
| 0E     | BOOL_AND    | R,R,R    |
| 0F     | BOOL_OR     | R,R,R    |

### 03 — FLOW CONTROL

| Opcode | Instruction | Operands |
| ------ | ----------- | -------- |
| 00     | JMP         | X        |
| 01     | JTRUE       | X        |
| 02     | JFALSE      | X        |
| 03     | JEQ         | X        |
| 04     | JNE         | X        |
| 05     | JLT         | X        |
| 06     | JLE         | X        |
| 07     | JGT         | X        |
| 08     | JGE         | X        |
| 09     | CALL        | X        |
| 0A     | CALL_ID     | E        |
| 0B     | RETURN      | —        |
| 0C     | HALT        | —        |
| 0D     | YIELD       | —        |
| 0E     | LOOP_BEGIN  | N,X      |
| 0F     | LOOP_END    | X        |

### 04 — SCOPE, STACK AND EXPRESSIONS

| Opcode | Instruction   | Operands |
| ------ | ------------- | -------- |
| 00     | PUSH          | R        |
| 01     | POP           | R        |
| 02     | DUP           | R        |
| 03     | DROP          | —        |
| 04     | FRAME_ENTER   | U        |
| 05     | FRAME_EXIT    | —        |
| 06     | SCOPE_BEGIN   | —        |
| 07     | SCOPE_END     | —        |
| 08     | EXPR_BEGIN    | E        |
| 09     | EXPR_END      | —        |
| 0A     | MATCH         | R,K,X    |
| 0B     | MATCH_RANGE   | R,K,K,X  |
| 0C     | MATCH_TYPE    | R,T,X    |
| 0D     | MATCH_DEFAULT | X        |
| 0E     | EXPR_AND      | R,R,R    |
| 0F     | EXPR_OR       | R,R,R    |

### 05 — CONTAINERS AND PERMUTATIONS

| Opcode | Instruction       | Operands |
| ------ | ----------------- | -------- |
| 00     | CONTAINER_NEW     | C,T      |
| 01     | CONTAINER_FREE    | C        |
| 02     | CONTAINER_INSERT  | C,R      |
| 03     | CONTAINER_REMOVE  | C,R      |
| 04     | CONTAINER_GET     | R,C,U    |
| 05     | CONTAINER_SET     | C,U,R    |
| 06     | CONTAINER_COUNT   | R,C      |
| 07     | CONTAINER_CLEAR   | C        |
| 08     | CONTAINER_FIND    | R,C,E    |
| 09     | CONTAINER_SORT    | C,E      |
| 0A     | CONTAINER_VIEW    | R,C,E    |
| 0B     | CONTAINER_FILTER  | R,C,E    |
| 0C     | CONTAINER_ITER    | R,C      |
| 0D     | CONTAINER_NEXT    | R        |
| 0E     | CONTAINER_COMPARE | R,R,E    |
| 0F     | CONTAINER_MERGE   | C,C      |

**Permutation extensions**

| Extended opcode | Instruction   | Operands |
| --------------- | ------------- | -------- |
| 010             | PERM_CREATE   | R,N      |
| 011             | PERM_SET      | R,U,U    |
| 012             | PERM_APPLY    | R,R,R    |
| 013             | PERM_INVERSE  | R,R      |
| 014             | PERM_COMPOSE  | R,R,R    |
| 015             | PERM_REPEAT   | R,U      |
| 016             | PERM_RANDOM   | R,N,U    |
| 017             | PERM_VALIDATE | R        |
| 018             | PERM_VECTOR   | R,V,V    |
| 019             | PERM_ARRAY    | R,H      |
| 01A             | PERM_BUFFER   | R,H      |
| 01B             | PERM_CHANNEL  | R,G      |

### 06 — OBJECTS AND SMART OBJECTS

| Opcode | Instruction      | Operands |
| ------ | ---------------- | -------- |
| 00     | OBJECT_LOAD      | O,H      |
| 01     | OBJECT_CREATE    | O,T      |
| 02     | OBJECT_CLONE     | O,O      |
| 03     | OBJECT_DESTROY   | O        |
| 04     | OBJECT_GET       | R,O,P    |
| 05     | OBJECT_SET       | O,P,R    |
| 06     | OBJECT_BIND      | O,P,E    |
| 07     | OBJECT_UNBIND    | O,P      |
| 08     | OBJECT_SUBSCRIBE | O,P,G    |
| 09     | OBJECT_NOTIFY    | O,P      |
| 0A     | OBJECT_UPDATE    | O        |
| 0B     | OBJECT_ATTACH    | O,O      |
| 0C     | OBJECT_DETACH    | O        |
| 0D     | OBJECT_QUERY     | O,E      |
| 0E     | OBJECT_CACHE     | O        |
| 0F     | OBJECT_RELEASE   | O        |

### 07 — SCENE AND WORLD

| Opcode | Instruction    | Operands |
| ------ | -------------- | -------- |
| 00     | WORLD_LOAD     | A        |
| 01     | WORLD_UNLOAD   | —        |
| 02     | SCENE_CREATE   | H        |
| 03     | SCENE_DESTROY  | H        |
| 04     | NODE_CREATE    | O,T      |
| 05     | NODE_DELETE    | O        |
| 06     | NODE_PARENT    | O,O      |
| 07     | NODE_UNPARENT  | O        |
| 08     | NODE_TRANSFORM | O,Q      |
| 09     | NODE_POSITION  | O,V      |
| 0A     | NODE_ROTATION  | O,Q      |
| 0B     | NODE_SCALE     | O,V      |
| 0C     | NODE_VISIBLE   | O,B      |
| 0D     | NODE_LAYER     | O,U      |
| 0E     | CAMERA_SET     | O        |
| 0F     | SCENE_COMMIT   | —        |

### 08 — ANIMATION, MOTION AND IK

| Opcode | Instruction      | Operands |
| ------ | ---------------- | -------- |
| 00     | MOTION_LOAD      | M        |
| 01     | MOTION_START     | M        |
| 02     | MOTION_STOP      | M        |
| 03     | MOTION_PAUSE     | M        |
| 04     | MOTION_RESUME    | M        |
| 05     | MOTION_BLEND     | M,M,F    |
| 06     | MOTION_WEIGHT    | M,F      |
| 07     | MOTION_TIME      | M,F      |
| 08     | MOTION_CURVE     | M,U      |
| 09     | MOTION_TARGET    | M,O      |
| 0A     | JOINT_GET        | R,O,J    |
| 0B     | JOINT_SET        | O,J,Q    |
| 0C     | IK_SOLVE         | O,J,J    |
| 0D     | IK_TARGET        | O,J,V    |
| 0E     | SKELETON_BIND    | O,H      |
| 0F     | ANIMATION_COMMIT | —        |

### 09 — GRAPHICS AND EFFECTS

| Opcode | Instruction    | Operands |
| ------ | -------------- | -------- |
| 00     | DRAW           | O        |
| 01     | DRAW_MODEL     | O,H      |
| 02     | DRAW_MESH      | O,H      |
| 03     | MATERIAL_SET   | O,H      |
| 04     | TEXT_DRAW      | O,K      |
| 05     | TEXT_STYLE     | O,H      |
| 06     | PARTICLE_START | O,H      |
| 07     | PARTICLE_STOP  | O        |
| 08     | EFFECT_ADD     | O,H      |
| 09     | EFFECT_REMOVE  | O,H      |
| 0A     | LIGHT_SET      | O,Q      |
| 0B     | SHADER_SET     | O,H      |
| 0C     | VIEWPORT_SET   | U,U,U,U  |
| 0D     | BLIT           | H,R      |
| 0E     | RENDER_TARGET  | H        |
| 0F     | RENDER_COMMIT  | —        |

### 0A — AUDIO AND SYNTHESIS

| Opcode | Instruction  | Operands |
| ------ | ------------ | -------- |
| 00     | AUDIO_LOAD   | A        |
| 01     | AUDIO_PLAY   | H        |
| 02     | AUDIO_STOP   | H        |
| 03     | AUDIO_PAUSE  | H        |
| 04     | AUDIO_VOLUME | H,F      |
| 05     | AUDIO_PAN    | H,F      |
| 06     | AUDIO_PITCH  | H,F      |
| 07     | SYNTH_CREATE | O,T      |
| 08     | OSCILLATOR   | O,U,F    |
| 09     | ENVELOPE     | O,U,F    |
| 0A     | FILTER       | O,U,F    |
| 0B     | LFO          | O,U,F    |
| 0C     | AUDIO_ROUTE  | O,O      |
| 0D     | AUDIO_MIX    | O,O,O    |
| 0E     | AUDIO_EVENT  | O,G      |
| 0F     | AUDIO_COMMIT | —        |

### 0B — INPUT AND HID

| Opcode | Instruction      | Operands |
| ------ | ---------------- | -------- |
| 00     | INPUT_POLL       | —        |
| 01     | INPUT_READ       | R,G      |
| 02     | INPUT_BIND       | G,E      |
| 03     | INPUT_UNBIND     | G        |
| 04     | KEY_STATE        | R,U      |
| 05     | POINTER_STATE    | V        |
| 06     | CONTROLLER_STATE | R,U      |
| 07     | MIDI_READ        | R        |
| 08     | MIDI_BIND        | G,E      |
| 09     | MIDI_NOTE_ON     | U,U      |
| 0A     | MIDI_NOTE_OFF    | U,U      |
| 0B     | MIDI_CC          | U,U      |
| 0C     | MIDI_PITCH       | U        |
| 0D     | MIDI_PRESSURE    | U        |
| 0E     | MIDI_PROGRAM     | U        |
| 0F     | INPUT_COMMIT     | —        |

### 0C — OUTPUT AND DEVICES

| Opcode | Instruction       | Operands |
| ------ | ----------------- | -------- |
| 00     | OUTPUT_WRITE      | G,R      |
| 01     | OUTPUT_BIND       | G,E      |
| 02     | HAPTIC_PULSE      | O,F,F    |
| 03     | HAPTIC_PATTERN    | O,H      |
| 04     | LIGHT_COLOR       | O,Q      |
| 05     | LIGHT_LEVEL       | O,F      |
| 06     | DEVICE_OPEN       | O,T      |
| 07     | DEVICE_CLOSE      | O        |
| 08     | DEVICE_QUERY      | R,O      |
| 09     | DEVICE_CAPABILITY | R,O,U    |
| 0A     | DISPLAY_MODE      | U        |
| 0B     | DISPLAY_PRESENT   | —        |
| 0C     | FEEDBACK_SEND     | O,H      |
| 0D     | FEEDBACK_STOP     | O        |
| 0E     | OUTPUT_QUEUE      | G,R      |
| 0F     | OUTPUT_COMMIT     | —        |

### 0D — COMMUNICATION AND STREAMING

| Opcode | Instruction      | Operands |
| ------ | ---------------- | -------- |
| 00     | STREAM_OPEN      | H        |
| 01     | STREAM_CLOSE     | H        |
| 02     | STREAM_READ      | R,H,N    |
| 03     | STREAM_WRITE     | H,R,N    |
| 04     | STREAM_SEEK      | H,U      |
| 05     | STREAM_STATUS    | R,H      |
| 06     | MESSAGE_SEND     | G,H      |
| 07     | MESSAGE_RECEIVE  | R,G      |
| 08     | REQUEST_SEND     | R,H      |
| 09     | RESPONSE_WAIT    | R        |
| 0A     | RESOURCE_REQUEST | A        |
| 0B     | RESOURCE_READY   | R,A      |
| 0C     | RESOURCE_RELEASE | A        |
| 0D     | EVENT_SEND       | G,R      |
| 0E     | EVENT_WAIT       | R,G      |
| 0F     | STREAM_COMMIT    | —        |

### 0E — EXTENSIONS AND SECURITY

| Opcode | Instruction       | Operands |
| ------ | ----------------- | -------- |
| 00     | EXTENSION_LOAD    | A        |
| 01     | EXTENSION_UNLOAD  | H        |
| 02     | EXTENSION_CALL    | H,E      |
| 03     | EXTENSION_QUERY   | R,H      |
| 04     | ADAPTER_LOAD      | A        |
| 05     | ADAPTER_BIND      | O,H      |
| 06     | ADAPTER_UNBIND    | O        |
| 07     | SIGNATURE_VERIFY  | R,H      |
| 08     | PACKAGE_VERIFY    | R,A      |
| 09     | PERMISSION_CHECK  | R,U      |
| 0A     | CAPABILITY_CHECK  | R,U      |
| 0B     | SANDBOX_ENTER     | U        |
| 0C     | SANDBOX_EXIT      | —        |
| 0D     | RESOURCE_VALIDATE | R,H      |
| 0E     | EXTENSION_STATUS  | R,H      |
| 0F     | SECURITY_COMMIT   | —        |

### 0F — SYSTEM AND RUNTIME

| Opcode | Instruction      | Operands |
| ------ | ---------------- | -------- |
| 00     | GET_TIME         | R        |
| 01     | GET_DELTA        | F        |
| 02     | GET_FRAME        | R        |
| 03     | GET_CAPABILITY   | R,U      |
| 04     | GET_MEMORY       | R        |
| 05     | SET_BUDGET       | U,U      |
| 06     | TASK_CREATE      | R,E      |
| 07     | TASK_STOP        | R        |
| 08     | TASK_WAIT        | R        |
| 09     | SCHEDULE         | R,U      |
| 0A     | CACHE_CLEAR      | U        |
| 0B     | DEBUG_BREAK      | —        |
| 0C     | TRACE            | R        |
| 0D     | ASSERT           | R        |
| 0E     | ERROR            | U        |
| 0F     | RUNTIME_SHUTDOWN | —        |

---

## 4. Extended opcode format

Operations beyond the base 0x00–0x0F range use an extended opcode encoding.

```
[GROUP][FF][EXTENDED_OPCODE: ULEB128][OPERANDS...]
```

For example:

```
05 FF 10 ...
```

Means group 05, extended opcode 0x10: `PERM_CREATE`.

Extended opcode values are scoped to their instruction group.

## 5. Core type reference

| Type ID | Type        | Description            |
| ------- | ----------- | ---------------------- |
| 00      | VOID        | No value               |
| 01      | BOOL        | Boolean                |
| 02      | U8          | Unsigned 8-bit         |
| 03      | I8          | Signed 8-bit           |
| 04      | U16         | Unsigned 16-bit        |
| 05      | I16         | Signed 16-bit          |
| 06      | U32         | Unsigned 32-bit        |
| 07      | I32         | Signed 32-bit          |
| 08      | U64         | Unsigned 64-bit        |
| 09      | I64         | Signed 64-bit          |
| 0A      | F32         | 32-bit floating point  |
| 0B      | F64         | 64-bit floating point  |
| 0C      | VEC2        | Two-component vector   |
| 0D      | VEC3        | Three-component vector |
| 0E      | VEC4        | Four-component vector  |
| 0F      | QUAT        | Quaternion             |
| 10      | MAT3        | 3×3 matrix             |
| 11      | MAT4        | 4×4 matrix             |
| 12      | ARRAY       | Typed array            |
| 13      | STRUCT      | Structured data        |
| 14      | HANDLE      | Resource/object handle |
| 15      | BUFFER      | Data buffer            |
| 16      | CONTAINER   | SER container          |
| 17      | OBJECT      | Smart Object           |
| 18      | PERMUTATION | Permutation sequence   |
| 19      | EVENT       | Runtime event          |

Types are resolved from the type table. The compiler performs type inference where possible; runtime type checks remain available at dynamic boundaries.

## 6. Vector operation reference

Vector operations use V registers.

| Extended opcode | Instruction   | Operands |
| --------------- | ------------- | -------- |
| 020             | VEC_ADD       | V,V,V    |
| 021             | VEC_SUB       | V,V,V    |
| 022             | VEC_MUL       | V,V,V    |
| 023             | VEC_SCALE     | V,V,F    |
| 024             | VEC_DOT       | F,V,V    |
| 025             | VEC_CROSS     | V,V,V    |
| 026             | VEC_LENGTH    | F,V      |
| 027             | VEC_NORMALIZE | V,V      |
| 028             | VEC_LERP      | V,V,V,F  |
| 029             | VEC_MIN       | V,V,V    |
| 02A             | VEC_MAX       | V,V,V    |
| 02B             | VEC_CLAMP     | V,V,V,V  |
| 02C             | MAT_MUL       | V,V,V    |
| 02D             | MAT_INVERSE   | V,V      |
| 02E             | QUAT_SLERP    | V,V,V,F  |
| 02F             | QUAT_MUL      | V,V,V    |

## 7. Motion and interpolation reference

| Curve ID | Curve       |
| -------- | ----------- |
| 00       | Linear      |
| 01       | Ease-in     |
| 02       | Ease-out    |
| 03       | Ease-in-out |
| 04       | Cubic       |
| 05       | Hermite     |
| 06       | Bezier      |
| 07       | Spring      |
| 08       | Step        |
| 09       | Catmull-Rom |

A `MOTION_SEGMENT` contains:

```
target_object
target_property
start_transform
end_transform
duration
interpolation_curve
blend_weight
constraints
completion_event
```

The VM schedules the segment and the animation engine evaluates it over time. A stream does not need to send a new transform for every rendered frame.

## 8. Bytecode package layout

```
SER_PACKAGE
 ├── HEADER
 ├── VERSION
 ├── TYPE_TABLE
 ├── CONSTANT_POOL
 ├── IDENTIFIER_TABLE
 ├── INSTRUCTION_STREAM
 ├── RESOURCE_MANIFEST
 ├── WORLD_PACKAGE
 ├── MOTION_SEGMENTS
 ├── PRESENTATION_PROFILE
 └── DEBUG_SYMBOLS (optional)
```

## 9. Assembly examples

```
; Integer addition
LOAD_IMM   R0, 10
LOAD_IMM   R1, 20
ADD        R2, R0, R1

; Combined comparison and branch
CMP        R0, R1
JLT        less_than

; Container search
CONTAINER_FIND R2, C0, E0

; Pattern match
MATCH      R0, K0, matched
MATCH_DEFAULT unmatched

; Vector interpolation
VEC_LERP   V2, V0, V1, F0

; Start a motion segment
MOTION_LOAD  M0
MOTION_START M0

; Start audio
AUDIO_LOAD A0
AUDIO_PLAY H0

; Bind a MIDI event to an expression
MIDI_BIND G0, E1
```

## 10. Runtime rules

1. Every opcode has a declared operand schema.
2. The decoder never guesses operand sizes.
3. Numeric identifiers replace textual names in executable bytecode.
4. Debug symbols may preserve readable names outside the executable stream.
5. Container search, sort, and filtering use SER expression/comparator definitions.
6. Permutation inversion is valid only for bijective permutations.
7. Dynamic types are checked at runtime; statically inferred types are validated during compilation.
8. Graphics, animation, audio, and device adapters execute through dedicated runtime subsystems.
9. The real-time audio callback must not allocate memory, perform blocking I/O, search containers, or wait for network resources.
10. All relative branches are measured from the instruction following the complete current instruction.
11. Resource handles must be validated before use.
12. Unknown mandatory opcodes must produce a defined compatibility error rather than being silently executed.

**Important implementation note:** This card defines the opcode names and operand schemas as a proposed baseline. Before generating a production assembler or decoder, the extended opcode allocations, register classes, branch conventions, and exact binary layouts should be frozen in the normative SER Bytecode specification.

The next useful step is to turn this registry into a machine-readable opcode definition file so the assembler, decoder, disassembler, and VM instruction dispatch tables all use the same source of truth.
