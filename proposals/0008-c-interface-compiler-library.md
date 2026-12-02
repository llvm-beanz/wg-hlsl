---
title: "[0008] - C interface for HLSL compiler as a library"
params:
  status: Under Consideration
  authors:
    - coopp: Cooper Partin
  sponsors:
    - coopp: Cooper Partin
---


* Issues:
  [#63631](https://github.com/llvm/llvm-project/issues/63631)

## Introduction

An effort is underway to modernize compilation of HLSL based shaders by adding
HLSL compilation to clang. This effort is a long term play that positions
HLSL shader compilation in a place that provides the most stability and
maintainability for the future by giving as many options to DirectX while the
GPU/NPU landscape evolves.

There are multiple ways to compile a shader today.
* dxc.exe - Executable that takes command line options and outputs bytecode
* IDxc** interfaces - COM-based library that is consumed by toolchains to
compile shaders.

## Motivation

One of the HLSL compiler's primary usage modes is as a library. The clang
compiler will also need to expose a library for toolchains to compile a shader.

## Proposed solution

The existing HLSL compiler's library support on Windows is COM based.
This is a non-starter for clang.  COM doesn't fit any of the
existing patterns and is considered to be a Windows-only thing.  Many
developers do not like COM and are immediately turned off on seeing it as a 
requirement.

A better fit in the clang architecture will be to introduce a library with one
or more c style exports to perform compilation tasks.

This export could be part of an existing shared library exposed from clang
(example: libClang, libTooling, etc) or a completely new library that is HLSL
specific. (example: libHlsl, libCompile).

This proposal defines a compilation API for clients migrating from DXC to
Clang. It does not provide binary compatibility with DXC's COM interfaces.

### Scope

The API covers compilation, input access, diagnostics, and emitted artifacts.
Driver-specific argument handling is separate from job execution.
IntelliSense moves to Language Server Protocol services. Linking, validation,
reflection inspection, and container manipulation belong to separate libraries
or proposals. Compilation can emit reflection data and debug information without
providing APIs to inspect those artifacts.

The [architecture](#architecture) below defines the proposed contracts.
The DXC inventory and examples describe existing behavior, not required API parity.

## Detailed design

[Architecture](#architecture)

### What is provided today in the DXC api?
The current DirectX shader compiler library is a nano-COM implementation that
supports the following features.

* [Include Handlers](#include-handlers)
* [Compiler](#shader-compiler)
* [Linker](#shader-linker)
* [Validation](#shader-validation)
* [Reflection Data Access](#shader-reflection)
* [DXIL Container Access](#dxil-container-access)
* [PDB Symbol Access](#shader-pdbs)
* [Intellisense Apis](#intellisense)

Only the compilation functionality is in scope for this proposal.
The remaining features identify migration dependencies for separate work.
Code snippets using the existing COM library are located
in [DXC api code snippets](#dxc-code-snippets).

### DXC Library Api descriptions and code snippets

The following interfaces are used to work with data being passed to/from the
DXC library.

#### Buffers

```c++
// Encoding defines to use with DxcBuffer
// For convenience, equivalent definitions to CP_UTF8 and CP_UTF16.
#define DXC_CP_UTF8 65001
#define DXC_CP_UTF16 1200
// Use DXC_CP_ACP for: Binary;  ANSI Text;  Autodetect UTF with BOM
#define DXC_CP_ACP 0

// Structure for supplying bytes or text input to Dxc APIs. Represents both
// text (DxcText) and non-text byte buffers (DxcBuffer).
struct DxcBuffer {
  LPCVOID Ptr;
  SIZE_T Size;
  UINT Encoding;
};
typedef DxcBuffer DxcText;

// General purpose buffers
struct IDxcBlob : public IUnknown {
public:
  LPVOID GetBufferPointer();
  SIZE_T GetBufferSize();
};

// String buffers that guarantee null-terminated text and the stated encoding
struct IDxcBlobEncoding : public IDxcBlob {
public:
  HRESULT GetEncoding(BOOL *pKnown, UINT32 *pCodePage);
};

struct IDxcBlobUtf16 : public IDxcBlobEncoding {
public:
  LPCWSTR GetStringPointer();
  SIZE_T GetStringLength();
};

struct IDxcBlobUtf8 : public IDxcBlobEncoding {
public:
  LPCSTR GetStringPointer();
  SIZE_T GetStringLength();
};
```

#### Status and other data
Errors, status, and other kinds of data are returned as an IDxcResult
interface. A unique DXC_OUT_KIND is defined for each different type of data
being returned.  The type of data is determined by the interface method used to
produce the IDxcResult.

Example:
IDxcCompiler3::Compile() and IDxcCompiler3::Disassemble() both return an 
IDxcResult.

```c++
typedef enum DXC_OUT_KIND {
  DXC_OUT_NONE = 0,
  DXC_OUT_OBJECT = 1,         // IDxcBlob - Shader or library object
  DXC_OUT_ERRORS = 2,         // IDxcBlobUtf8 or IDxcBlobUtf16
  DXC_OUT_PDB = 3,            // IDxcBlob
  DXC_OUT_SHADER_HASH = 4,    // IDxcBlob - DxcShaderHash of shader or shader
                              // with source info (-Zsb/-Zss)
  DXC_OUT_DISASSEMBLY = 5,    // IDxcBlobUtf8/16 - from Disassemble
  DXC_OUT_HLSL = 6,           // IDxcBlobUtf8/16 - from Preprocessor or Rewriter
  DXC_OUT_TEXT = 7,           // IDxcBlobUtf8/16 - other text, such as -ast-dump
                              // or -Odump
  DXC_OUT_REFLECTION = 8,     // IDxcBlob - RDAT part with reflection data
  DXC_OUT_ROOT_SIGNATURE = 9, // IDxcBlob - Serialized root signature output
  DXC_OUT_EXTRA_OUTPUTS  = 10,// IDxcExtraResults - Extra outputs

  DXC_OUT_FORCE_DWORD = 0xFFFFFFFF
} DXC_OUT_KIND;

struct IDxcOperationResult : public IUnknown {
  HRESULT GetStatus(HRESULT *pStatus);
};

struct IDxcResult : public IDxcOperationResult {
  BOOL HasOutput(DXC_OUT_KIND dxcOutKind);
  HRESULT GetOutput(DXC_OUT_KIND dxcOutKind,
                    REFIID iid, void **ppvObject,
                    IDxcBlobUtf16 **ppOutputName);
  UINT32 GetNumOutputs();
  DXC_OUT_KIND GetOutputByIndex(UINT32 Index);
  DXC_OUT_KIND PrimaryOutput();
};
```

#### IDxcUtils
The shader compiler library also provides a set of utility functions via
IDxcUtils. This can be used to create/consume the different data in the forms
referred to above. It is obtained by calling DxcCreateInstance().

```c++
com_ptr<IDxcUtils> utils;
check_hresult(DxcCreateInstance(CLSID_DxcUtils, IID_PPV_ARGS(utils.put())));
```

```c++
struct IDxcUtils : public IUnknown {
  // Create a sub-blob that holds a reference to the outer blob and points to
  // its memory.
  HRESULT CreateBlobFromBlob(
    IDxcBlob *pBlob,
    UINT32 offset,
    UINT32 length,
    IDxcBlob **ppResult);

  // Creates a blob referencing existing memory, with no copy.
  HRESULT CreateBlobFromPinned(
    LPCVOID pData,
    UINT32 size,
    UINT32 codePage,
    IDxcBlobEncoding **pBlobEncoding);

  // Create blob, taking ownership of memory allocated with supplied allocator.
  HRESULT MoveToBlob(
    LPCVOID pData,
    IMalloc *pIMalloc,
    UINT32 size,
    UINT32 codePage,
    IDxcBlobEncoding **pBlobEncoding);

  // Copy blob contents to memory owned by the new blob.
  HRESULT CreateBlob(
    LPCVOID pData,
    UINT32 size,
    UINT32 codePage,
    IDxcBlobEncoding **pBlobEncoding);

  HRESULT LoadFile(
    LPCWSTR pFileName,
    UINT32* pCodePage,
    IDxcBlobEncoding **pBlobEncoding);

  HRESULT CreateReadOnlyStreamFromBlob(
    IDxcBlob *pBlob,
    IStream **ppStream);

  HRESULT CreateDefaultIncludeHandler(
    IDxcIncludeHandler **ppResult);

  // Convert or return matching encoded text blobs
  HRESULT GetBlobAsUtf8(
    IDxcBlob *pBlob,
    IDxcBlobUtf8 **pBlobEncoding);

  HRESULT GetBlobAsUtf16(
    IDxcBlob *pBlob,
    IDxcBlobUtf16 **pBlobEncoding);

  HRESULT GetDxilContainerPart(
    const DxcBuffer *pShader,
    UINT32 DxcPart,
    void **ppPartData,
    UINT32 *pPartSizeInBytes);

  // Create reflection interface from serialized Dxil container, or 
  // DXC_PART_REFLECTION_DATA.
  HRESULT CreateReflection(
    const DxcBuffer *pData,
    REFIID iid, void **ppvReflection);

  // Create arguments for IDxcCompiler2::Compile
  HRESULT BuildArguments(
    LPCWSTR pSourceName,      // Optional file name for pSource. Used in errors
                              // and include handlers.
    LPCWSTR pEntryPoint,      // Entry point name. (-E)
    LPCWSTR pTargetProfile,   // Shader profile to compile. (-T)
    LPCWSTR *pArguments,      // Array of pointers to arguments
    UINT32 argCount,          // Number of arguments
    const DxcDefine *pDefines,// Array of defines
    UINT32 defineCount,       // Number of defines
    IDxcCompilerArgs **ppArgs); // Arguments you can use with Compile() method

  // Takes the shader PDB and returns the hash and the container inside it
  HRESULT GetPDBContents(
    IDxcBlob *pPDBBlob, IDxcBlob **ppHash,
    IDxcBlob **ppContainer);
};
```

### Features supported in DirectX shader compiler library (dxcapi.h)
#### Include Handlers
Provided to customize the handling of include directives. An implementation of
the following interface is provided as a hook into compilation. A default
implementation that reads include files from the filesystem can also be created
using IDxcUtils::CreateDefaultIncludeHandler.

```c++
struct IDxcIncludeHandler : public IUnknown {
  HRESULT STDMETHODCALLTYPE LoadSource(
    LPCWSTR pFilename,            // candidate filename.
    IDxcBlob **ppIncludeSource);  // resultant source object for included file,
                                  // nullptr if not found.
};
```

#### Shader Compiler
IDxcCompiler3 is the most current entrypoint for compiling a shader or 
disassembling DXIL containers/bitcode.

Provides support for:
* Compiling a single entry point to the target shader model
* Compiling a library to a library target (using -R lib_*)
* Compiling a rootsignature (-T rootsig_*)
* Preprocessing HLSL source (-P)
* Disassembling DXIL container or bitcode

```c++
struct IDxcCompiler3 : public IUnknown {
  HRESULT Compile(
    const DxcBuffer *pSource,            // source text to compile
    LPCWSTR *pArguments,                 // array of pointers to arguments
    UINT32 argCount,                     // number of arguments
    IDxcIncludeHandler *pIncludeHandler, // user-provided interface to handle
                                         // #include directives (optional)
    REFIID riid, LPVOID *ppResult);      // IDxcResult: status, buffer, and
                                         // errors

  HRESULT Disassemble(
    const DxcBuffer *pObject,            // dxil container or bitcode
    REFIID riid, LPVOID *ppResult);      // IDxcResult: status, disassembly
                                         // text, and errors
};
```

#### Shader Linker
Links a shader and produces a shader blob that can be consumed by the D3D
runtime.

TODO: Does IDxcCompiler3 cover this already?

```c++
struct IDxcLinker : public IUnknown {
public:
  // Register a library with name to reference it later.
  HRESULT RegisterLibrary(
    LPCWSTR pLibName,
    IDxcBlob *pLib);

  // Links the shader and produces a shader blob that the Direct3D runtime can
  // use.
  HRESULT Link(
    LPCWSTR pEntryName,              // Entry point name
    LPCWSTR pTargetProfile,          // shader profile to link
    const LPCWSTR *pLibNames,        // Array of library names to link
    UINT32 libCount,                 // Number of libraries to link
    const LPCWSTR *pArguments,       // Array of pointers to arguments
    UINT32 argCount,                 // Number of arguments
    IDxcOperationResult **ppResult); // output status, buffer, and errors
};
```

#### DXIL Container Access
The following interfaces are used to create/manipulate DXIL containers.

```c++
struct IDxcContainerBuilder : public IUnknown {
  HRESULT Load(IDxcBlob *pDxilContainerHeader);      // Loads a container
  HRESULT AddPart(UINT32 fourCC, IDxcBlob *pSource); // Add a part to container
  HRESULT RemovePart(UINT32 fourCC);               // Remove part from container
  // Builds a container of the given container builder state
  HRESULT SerializeContainer(IDxcOperationResult **ppResult); 
};

struct IDxcAssembler : public IUnknown {
  // Assemble dxil in ll or llvm bitcode to DXIL container.
  HRESULT AssembleToContainer(
    IDxcBlob *pShader,               // shader to assemble
    IDxcOperationResult **ppResult); // output status, buffer, and errors
};
```

#### Shader Reflection
A DXIL container can be inspected and different parts can be accessed using
IDxcContinerReflection. ID3D12ShaderReflection can also be retrieved using
IDxcUtils::CreateReflection and passing REFLECTION_DATA returned from 
IDxcResult::GetOutput().

```c++
#define DXC_PART_PDB                      DXC_FOURCC('I', 'L', 'D', 'B')
#define DXC_PART_PDB_NAME                 DXC_FOURCC('I', 'L', 'D', 'N')
#define DXC_PART_PRIVATE_DATA             DXC_FOURCC('P', 'R', 'I', 'V')
#define DXC_PART_ROOT_SIGNATURE           DXC_FOURCC('R', 'T', 'S', '0')
#define DXC_PART_DXIL                     DXC_FOURCC('D', 'X', 'I', 'L')
#define DXC_PART_REFLECTION_DATA          DXC_FOURCC('S', 'T', 'A', 'T')
#define DXC_PART_SHADER_HASH              DXC_FOURCC('H', 'A', 'S', 'H')
#define DXC_PART_INPUT_SIGNATURE          DXC_FOURCC('I', 'S', 'G', '1')
#define DXC_PART_OUTPUT_SIGNATURE         DXC_FOURCC('O', 'S', 'G', '1')
#define DXC_PART_PATCH_CONSTANT_SIGNATURE DXC_FOURCC('P', 'S', 'G', '1')

struct IDxcContainerReflection : public IUnknown {
  HRESULT Load(IDxcBlob *pContainer); // Container to load.
  HRESULT GetPartCount(UINT32 *pResult);
  HRESULT GetPartKind(UINT32 idx, UINT32 *pResult);
  HRESULT GetPartContent(UINT32 idx, IDxcBlob **ppResult);
  HRESULT FindFirstPartKind(UINT32 kind, UINT32 *pResult);
  HRESULT GetPartReflection(UINT32 idx, REFIID iid, void **ppvObject);
};
```

ID3D12ShaderReflection provides access to descriptions and other information
about the many different parts of the shader.

* [Shader Description](#shader-description)
* [Buffers](#shader-buffers-description)
* [Variables and type information](#shader-types-and-variables)
* [Functions and parameters](#shader-functions-and-parameters)

```c++
struct ID3D12ShaderReflection : public IUnknown {
    HRESULT GetDesc(D3D12_SHADER_DESC *pDesc);
    
    ID3D12ShaderReflectionConstantBuffer* GetConstantBufferByIndex(UINT Index);
    ID3D12ShaderReflectionConstantBuffer* GetConstantBufferByName(LPCSTR Name);
    
    HRESULT GetResourceBindingDesc(UINT ResourceIndex,
                                   D3D12_SHADER_INPUT_BIND_DESC *pDesc);
    
    HRESULT GetInputParameterDesc(UINT ParameterIndex,
                                  D3D12_SIGNATURE_PARAMETER_DESC *pDesc);
    HRESULT GetOutputParameterDesc(UINT ParameterIndex,
                                   D3D12_SIGNATURE_PARAMETER_DESC *pDesc);
    HRESULT GetPatchConstantParameterDesc(UINT ParameterIndex,
                                          D3D12_SIGNATURE_PARAMETER_DESC *pDesc);

    ID3D12ShaderReflectionVariable* GetVariableByName(LPCSTR Name);

    HRESULT GetResourceBindingDescByName(LPCSTR Name,
                                         D3D12_SHADER_INPUT_BIND_DESC *pDesc);

    UINT GetMovInstructionCount();
    UINT GetMovcInstructionCount();
    UINT GetConversionInstructionCount();
    UINT GetBitwiseInstructionCount();
    
    D3D_PRIMITIVE GetGSInputPrimitive();
    BOOL IsSampleFrequencyShader();

    UINT GetNumInterfaceSlots();
    HRESULT GetMinFeatureLevel(D3D_FEATURE_LEVEL* pLevel);

    UINT GetThreadGroupSize(UINT* pSizeX,
                            UINT* pSizeY,
                            UINT* pSizeZ);

    UINT64 GetRequiresFlags();
};

```

#### Shader Description
The shader description reports stats/totals for the different types in a shader.

```c++
typedef D3D_TESSELLATOR_DOMAIN D3D12_TESSELLATOR_DOMAIN;
typedef D3D_TESSELLATOR_PARTITIONING D3D12_TESSELLATOR_PARTITIONING;
typedef D3D_TESSELLATOR_OUTPUT_PRIMITIVE D3D12_TESSELLATOR_OUTPUT_PRIMITIVE;

typedef struct _D3D12_SHADER_DESC
{
    UINT Version;                // Shader version
    LPCSTR Creator;              // Creator string
    UINT Flags;                  // Shader compilation/parse flags
         
    UINT ConstantBuffers;        // Number of constant buffers
    UINT BoundResources;         // Number of bound resources
    UINT InputParameters;        // Number of parameters in the input signature
    UINT OutputParameters;       // Number of parameters in the output signature
     
    UINT InstructionCount;       // Number of emitted instructions
    UINT TempRegisterCount;      // Number of temporary registers used 
    UINT TempArrayCount;         // Number of temporary arrays used
    UINT DefCount;               // Number of constant defines 
    UINT DclCount;               // Number of declarations (input + output)
    UINT TextureNormalInstructions;   // Number of non-categorized texture
                                      // instructions
    UINT TextureLoadInstructions;     // Number of texture load instructions
    UINT TextureCompInstructions;     // Number of texture comparison
                                      // instructions
    UINT TextureBiasInstructions;     // Number of texture bias instructions
    UINT TextureGradientInstructions; // Number of texture gradient instructions
    UINT FloatInstructionCount;       // Number of floating point arithmetic
                                      // instructions used
    UINT IntInstructionCount;         // Number of signed integer arithmetic
                                      // instructions used
    UINT UintInstructionCount;        // Number of unsigned integer arithmetic
                                      // instructions used
    UINT StaticFlowControlCount;      // Number of static flow control
                                      // instructions used
    UINT DynamicFlowControlCount;     // Number of dynamic flow control
                                      // instructions used
    UINT MacroInstructionCount;       // Number of macro instructions used
    UINT ArrayInstructionCount;       // Number of array instructions used
    UINT CutInstructionCount;         // Number of cut instructions used
    UINT EmitInstructionCount;        // Number of emit instructions used
    D3D_PRIMITIVE_TOPOLOGY  GSOutputTopology; // Geometry shader output topology
    UINT GSMaxOutputVertexCount; // Geometry shader maximum output vertex count
    D3D_PRIMITIVE InputPrimitive;// GS/HS input primitive
    UINT PatchConstantParameters;// Number of parameters in the patch constant
                                 // signature
    UINT cGSInstanceCount;       // Number of Geometry shader instances
    UINT cControlPoints;         // Number of control points in the HS->DS stage
    D3D_TESSELLATOR_OUTPUT_PRIMITIVE HSOutputPrimitive; // Primitive output by
                                                        // the tessellator
    D3D_TESSELLATOR_PARTITIONING HSPartitioning; // Partitioning mode of the
                                                 // tessellator
    D3D_TESSELLATOR_DOMAIN  TessellatorDomain;   // Domain of the tessellator
                                                 // (quad, tri, isoline)
    // instruction counts
    UINT cBarrierInstructions;     // Number of barrier instructions in a
                                   // compute shader
    UINT cInterlockedInstructions; // Number of interlocked instructions
    UINT cTextureStoreInstructions;// Number of texture writes
} D3D12_SHADER_DESC;
```

#### Shader Buffers Description

```c++
typedef enum _D3D_CBUFFER_TYPE
{
  D3D_CT_CBUFFER	= 0,
  D3D_CT_TBUFFER	= ( D3D_CT_CBUFFER + 1 ) ,
  D3D_CT_INTERFACE_POINTERS	= ( D3D_CT_TBUFFER + 1 ) ,
  D3D_CT_RESOURCE_BIND_INFO	= ( D3D_CT_INTERFACE_POINTERS + 1 ) ,
  D3D10_CT_CBUFFER	= D3D_CT_CBUFFER,
  D3D10_CT_TBUFFER	= D3D_CT_TBUFFER,
  D3D11_CT_CBUFFER	= D3D_CT_CBUFFER,
  D3D11_CT_TBUFFER	= D3D_CT_TBUFFER,
  D3D11_CT_INTERFACE_POINTERS	= D3D_CT_INTERFACE_POINTERS,
  D3D11_CT_RESOURCE_BIND_INFO	= D3D_CT_RESOURCE_BIND_INFO
}	D3D_CBUFFER_TYPE;

typedef D3D_CBUFFER_TYPE D3D12_CBUFFER_TYPE;

typedef struct _D3D12_SHADER_BUFFER_DESC
{
    LPCSTR           Name;      // Name of the constant buffer
    D3D_CBUFFER_TYPE Type;      // Indicates type of buffer content
    UINT             Variables; // Number of member variables
    UINT             Size;      // Size of CB (in bytes)
    UINT             uFlags;    // Buffer description flags
} D3D12_SHADER_BUFFER_DESC;


struct ID3D12ShaderReflectionConstantBuffer : public IUnknown {
    HRESULT GetDesc(D3D12_SHADER_BUFFER_DESC *pDesc);    
    ID3D12ShaderReflectionVariable* GetVariableByIndex(UINT Index);
    ID3D12ShaderReflectionVariable* GetVariableByName(LPCSTR Name);
};

```

#### Shader Types and Variables

```c++
typedef struct _D3D12_SHADER_TYPE_DESC
{
    D3D_SHADER_VARIABLE_CLASS   Class; // (e.g. object, matrix, etc.)
    D3D_SHADER_VARIABLE_TYPE    Type;  // (e.g. float, sampler, etc.)
    UINT Rows;    // Number of rows (for matrices, 1 for other numeric, 0 if
                  // not applicable)
    UINT Columns; // Number of columns (for vectors & matrices, 1 for other
                  // numeric, 0 if not applicable)
    UINT Elements;// Number of elements (0 if not an array)
    UINT Members; // Number of members (0 if not a structure)
    UINT Offset;  // Offset from the start of structure (0 if not a structure
                  // member)
    LPCSTR Name;  // Name of type, can be NULL
} D3D12_SHADER_TYPE_DESC;

struct ID3D12ShaderReflectionType : public IUnknown {
    HRESULT GetDesc(D3D12_SHADER_TYPE_DESC *pDesc);
    ID3D12ShaderReflectionType* GetMemberTypeByIndex(UINT Index);
    ID3D12ShaderReflectionType* GetMemberTypeByName(LPCSTR Name);
    LPCSTR, GetMemberTypeName(UINT Index);
    HRESULT IsEqual(ID3D12ShaderReflectionType* pType);
    ID3D12ShaderReflectionType* GetSubType();
    ID3D12ShaderReflectionType* GetBaseClass();
    UINT GetNumInterfaces();
    ID3D12ShaderReflectionType* GetInterfaceByIndex(UINT uIndex);
    HRESULT IsOfType(ID3D12ShaderReflectionType* pType);
    HRESULT ImplementsInterface(ID3D12ShaderReflectionType* pBase);
};

typedef struct _D3D12_SHADER_VARIABLE_DESC
{
    LPCSTR Name;           // Name of the variable
    UINT   StartOffset;    // Offset in constant buffer's backing store
    UINT   Size;           // Size of variable (in bytes)
    UINT   uFlags;         // Variable flags
    LPVOID DefaultValue;   // Raw pointer to default value
    UINT   StartTexture;   // First texture index (or -1 if no textures used)
    UINT   TextureSize;    // Number of texture slots possibly used.
    UINT   StartSampler;   // First sampler index (or -1 if no textures used)
    UINT   SamplerSize;    // Number of sampler slots possibly used.
} D3D12_SHADER_VARIABLE_DESC;

struct ID3D12ShaderReflectionVariable : public IUnknown {
    HRESULT GetDesc(D3D12_SHADER_VARIABLE_DESC *pDesc);
    ID3D12ShaderReflectionType* GetType();
    ID3D12ShaderReflectionConstantBuffer* GetBuffer();
    UINT GetInterfaceSlot(UINT uArrayIndex);
};

```

#### Shader Functions and Parameters

```c++
typedef struct _D3D12_LIBRARY_DESC
{
    LPCSTR Creator;     // The name of the originator of the library.
    UINT Flags;         // Compilation flags.
    UINT FunctionCount; // Number of functions exported from the library.
} D3D12_LIBRARY_DESC;

struct ID3D12LibraryReflection : public IUnknown {
    HRESULT GetDesc(D3D12_LIBRARY_DESC* pDesc);    
    ID3D12FunctionReflection* GetFunctionByIndex(INT FunctionIndex);
};

typedef struct _D3D12_FUNCTION_DESC
{
    UINT Version;                   // Shader version
    LPCSTR Creator;                 // Creator string
    UINT Flags;                     // Shader compilation/parse flags
    
    UINT ConstantBuffers;           // Number of constant buffers
    UINT BoundResources;            // Number of bound resources

    UINT InstructionCount;          // Number of emitted instructions
    UINT TempRegisterCount;         // Number of temporary registers used 
    UINT TempArrayCount;            // Number of temporary arrays used
    UINT DefCount;                  // Number of constant defines 
    UINT DclCount;                  // Number of declarations (input + output)
    UINT TextureNormalInstructions; // Number of non-categorized texture
                                    // instructions
    UINT TextureLoadInstructions;   // Number of texture load instructions
    UINT TextureCompInstructions;   // Number of texture comparison instructions
    UINT TextureBiasInstructions;   // Number of texture bias instructions
    UINT TextureGradientInstructions; // Number of texture gradient instructions
    UINT FloatInstructionCount;     // Number of floating point arithmetic
                                    // instructions used
    UINT IntInstructionCount;       // Number of signed integer arithmetic
                                    // instructions used
    UINT UintInstructionCount;      // Number of unsigned integer arithmetic
                                    // instructions used
    UINT StaticFlowControlCount;    // Number of static flow control
                                    // instructions used
    UINT DynamicFlowControlCount;   // Number of dynamic flow control
                                    // instructions used
    UINT MacroInstructionCount;     // Number of macro instructions used
    UINT ArrayInstructionCount;     // Number of array instructions used
    UINT MovInstructionCount;       // Number of mov instructions used
    UINT MovcInstructionCount;      // Number of movc instructions used
    UINT ConversionInstructionCount;// Number of type conversion instructions
                                    // used
    UINT BitwiseInstructionCount;   // Number of bitwise arithmetic instructions
                                    // used
    D3D_FEATURE_LEVEL MinFeatureLevel;  // Min target of the function byte code
    UINT64 RequiredFeatureFlags;    // Required feature flags

    LPCSTR Name;                    // Function name
    INT FunctionParameterCount;     // Number of logical parameters in the
                                    // function signature (not including return)
    BOOL HasReturn;                 // TRUE, if function returns a value,
                                    // false - it is a subroutine
    BOOL Has10Level9VertexShader;   // TRUE, if there is a 10L9 VS blob
    BOOL Has10Level9PixelShader;    // TRUE, if there is a 10L9 PS blob
} D3D12_FUNCTION_DESC;

struct ID3D12FunctionReflection : public IUnknown {
    HRESULT GetDesc(D3D12_FUNCTION_DESC* pDesc); 
    ID3D12ShaderReflectionConstantBuffer* GetConstantBufferByIndex(UINT BufferIndex);
    ID3D12ShaderReflectionConstantBuffer* GetConstantBufferByName(LPCSTR Name);
    HRESULT GetResourceBindingDesc(UINT ResourceIndex,
                                   D3D12_SHADER_INPUT_BIND_DESC* pDesc);
    
    ID3D12ShaderReflectionVariable* GetVariableByName(LPCSTR Name);
    HRESULT GetResourceBindingDescByName(LPCSTR Name,
                                         D3D12_SHADER_INPUT_BIND_DESC * pDesc) PURE;

    // Use D3D_RETURN_PARAMETER_INDEX to get description of the return value.
    ID3D12FunctionParameterReflection *, GetFunctionParameter)(THIS_ _In_ INT ParameterIndex) PURE;
};

typedef struct _D3D12_PARAMETER_DESC
{
    LPCSTR Name;                     // Parameter name.
    LPCSTR SemanticName;             // Parameter semantic name (+index).
    D3D_SHADER_VARIABLE_TYPE Type;   // Element type.
    D3D_SHADER_VARIABLE_CLASS Class; // Scalar/Vector/Matrix.
    UINT Rows;                       // Rows are for matrix parameters.
    UINT Columns;                    // Components or Columns in matrix.
    D3D_INTERPOLATION_MODE InterpolationMode;  // Interpolation mode.
    D3D_PARAMETER_FLAGS Flags; // Parameter modifiers.

    UINT FirstInRegister;      // The first input register for this parameter.
    UINT FirstInComponent;     // The first input register component for this
                               // parameter.
    UINT FirstOutRegister;     // The first output register for this parameter.
    UINT FirstOutComponent;    // The first output register component for this
                               // parameter.
} D3D12_PARAMETER_DESC;

struct ID3D12FunctionParameterReflection : public IUnknown {
    HRESULT GetDesc(D3D12_PARAMETER_DESC* pDesc);
};

```

#### Shader PDBs
A PDB utility library is provided and can operate on existing PDB data or
DXIL and provides access to symbol information for a shader. This is useful for
inspecting symbols to get a deeper view and provide better shader debugging
experience. 

```c++
struct IDxcPdbUtils : public IUnknown {
  HRESULT Load(IDxcBlob *pPdbOrDxil);

  HRESULT GetSourceCount(UINT32 *pCount);
  HRESULT GetSource(UINT32 uIndex, IDxcBlobEncoding **ppResult);
  HRESULT GetSourceName(UINT32 uIndex, BSTR *pResult);

  HRESULT GetFlagCount(UINT32 *pCount);
  HRESULT GetFlag(UINT32 uIndex, BSTR *pResult);

  HRESULT GetArgCount(UINT32 *pCount);
  HRESULT GetArg(UINT32 uIndex, BSTR *pResult);

  HRESULT GetArgPairCount(UINT32 *pCount);
  HRESULT GetArgPair(UINT32 uIndex, BSTR *pName, BSTR *pValue);

  HRESULT GetDefineCount(UINT32 *pCount);
  HRESULT GetDefine(UINT32 uIndex, BSTR *pResult);

  HRESULT GetTargetProfile(BSTR *pResult);
  HRESULT GetEntryPoint(BSTR *pResult);
  HRESULT GetMainFileName(BSTR *pResult);

  HRESULT GetHash(IDxcBlob **ppResult);
  HRESULT GetName(BSTR *pResult);

  BOOL IsFullPDB();
  HRESULT GetFullPDB(IDxcBlob **ppFullPDB) = 0;
  HRESULT GetVersionInfo(IDxcVersionInfo **ppVersionInfo) = 0;

  HRESULT SetCompiler(IDxcCompiler3 *pCompiler);
  HRESULT CompileForFullPDB(IDxcResult **ppResult);
  HRESULT OverrideArgs(DxcArgPair *pArgPairs, UINT32 uNumArgPairs);
  HRESULT OverrideRootSignature(const WCHAR *pRootSignature);
};
```

#### Intellisense
There is a whole additional set of interfaces shipped as part of the dxc
compiler download included in dxcisense.h.  These interfaces are used to
implement shader source GUI experiences.  

These interfaces are listed as existing DXC functionality, not proposed C API
entry points. PIX is an example of a current consumer. Clang editor integration
will use Language Server Protocol services instead of reproducing these interfaces.
[Language Server Protocol](https://learn.microsoft.com/en-us/visualstudio/extensibility/language-server-protocol?view=vs-2022)

```c++
struct IDxcCursor;
struct IDxcDiagnostic;
struct IDxcFile;
struct IDxcInclusion;
struct IDxcIntelliSense;
struct IDxcIndex;
struct IDxcSourceLocation;
struct IDxcSourceRange;
struct IDxcToken;
struct IDxcTranslationUnit;
struct IDxcType;
struct IDxcUnsavedFile;
struct IDxcCodeCompleteResults;
struct IDxcCompletionResult;
struct IDxcCompletionString;
```

#### Shader Validation
Validates a shader with/without debug information. This is useful for
tooling that wants to deeper inspect and understand the quality of a shader.

```c++
static const UINT32 DxcValidatorFlags_Default = 0;
static const UINT32 DxcValidatorFlags_InPlaceEdit = 1;  // validator is allowed
                                                        // to update shader
                                                        // blob in-place.
static const UINT32 DxcValidatorFlags_RootSignatureOnly = 2;
static const UINT32 DxcValidatorFlags_ModuleOnly = 4;
static const UINT32 DxcValidatorFlags_ValidMask = 0x7;

struct IDxcValidator : public IUnknown {
  HRESULT Validate(
    IDxcBlob *pShader,               // shader to validate
    UINT32 Flags,                    // Validation flags
    IDxcOperationResult **ppResult); // output status, buffer, and errors
};

struct IDxcValidator2 : public IDxcValidator {
  HRESULT ValidateWithDebug(
    IDxcBlob *pShader,               // shader to validate.
    UINT32 Flags,                    // validation flags.
    DxcBuffer *pOptDebugBitcode,     // optional debug module bitcode to
                                     // provide line numbers
    IDxcOperationResult **ppResult); // output status, buffer, and errors
};
```

#### Shader Optimizer
An optimizer can be run over a shader and return information about the
different passes involved.

```c++
struct IDxcOptimizerPass : public IUnknown {
  HRESULT GetOptionName(LPWSTR *ppResult);
  HRESULT GetDescription(LPWSTR *ppResult);
  HRESULT GetOptionArgCount(UINT32 *pCount);
  HRESULT GetOptionArgName(UINT32 argIndex, LPWSTR *ppResult);
  HRESULT GetOptionArgDescription(UINT32 argIndex, LPWSTR *ppResult);
};

struct IDxcOptimizer : public IUnknown {
  HRESULT GetAvailablePassCount(_Out_ UINT32 *pCount) = 0;
  HRESULT GetAvailablePass(UINT32 index, IDxcOptimizerPass** ppResult);
  HRESULT RunOptimizer(IDxcBlob *pBlob,
    LPCWSTR *ppOptions, UINT32 optionCount,
    IDxcBlob **pOutputModule,
    IDxcBlobEncoding **ppOutputText);
};
```

## DXC Code Snippets

### Compiling a shader

```c++
com_ptr<IDxcUtils> utils;
check_hresult(DxcCreateInstance(CLSID_DxcUtils, IID_PPV_ARGS(utils.put())));

com_ptr<IDxcBlobEncoding> shaderSource;
check_hresult(utils->LoadFile(L"shader.hlsl", nullptr, shaderSource.put()));

DxcBuffer sourceBuffer;
sourceBuffer.Ptr = shaderSource->GetBufferPointer();
sourceBuffer.Size = shaderSource->GetBufferSize();
sourceBuffer.Encoding = 0;

com_ptr<IDxcCompiler3> compiler;
check_hresult(DxcCreateInstance(CLSID_DxcCompiler, IID_PPV_ARGS(compiler.put())));

std::vector<const wchar_t*> arguments;
arguments.push_back(L"-E");
arguments.push_back(L"VSMain");
arguments.push_back(L"-T");
arguments.push_back(L"vs_6_6");
arguments.push_back(DXC_ARG_WARNINGS_ARE_ERRORS); //-WX
arguments.push_back(DXC_ARG_DEBUG);               //-Zi

com_ptr<IDxcResult> compileResult;
check_hresult(compiler->Compile(
    &sourceBuffer,
    arguments.data(),
    static_cast<uint32_t>(arguments.size()),
    nullptr,
    IID_PPV_ARGS(compileResult.put())));

com_ptr<IDxcBlobUtf8> errors;
check_hresult(compileResult->GetOutput(DXC_OUT_ERRORS, IID_PPV_ARGS(errors.put()),nullptr));
if (errors && errors->GetStringLength() > 0) {
    // Compile failed, details are in errors->GetStringPointer()
} else {
    // Compile succeeded
}
```

### Optimizing a shader
A shader can be optimized by providing different passes lists to the optimizer.
The code below shows how to get the optimizations performed and how to call
into the IDxcOptimizer with a pass list.

Passes can also be added as arguments for compilation.

```c++
    // Collect optimization passes and list them
    arguments.push_back(L"-Odump");

    com_ptr<IDxcResult> dumpResult;
    check_hresult(compiler->Compile(
        &sourceBuffer,
        arguments.data(),
        static_cast<uint32_t>(arguments.size()),
        nullptr,
        IID_PPV_ARGS(dumpResult.put())));

    check_hresult(dumpResult->GetOutput(DXC_OUT_ERRORS, IID_PPV_ARGS(errors.put()), nullptr));
    if (errors && errors->GetStringLength() > 0) {
        // Compile failed, details are in errors->GetStringPointer()
    } else {
        // Compile succeeded
    }

    com_ptr<IDxcBlobUtf8> passes;
    check_hresult(dumpResult->GetOutput(DXC_OUT_TEXT, IID_PPV_ARGS(passes.put()), nullptr));
    if (passes && passes->GetStringLength() > 0) {
        // Passes are crlf separated and are in passes->GetStringPointer()
    }
    else {
        // no passes found
    }
```

#### Example output of passes
```
# Per-function passes
-opt-fn-passes
-tti
-verify
-targetlibinfo
-tbaa
-scoped-noalias
-basicaa
-simplifycfg
-lower-expect
# Per-module passes
-opt-mod-passes
-tti
-hlsl-hlensure
-dxil-rewrite-output-arg-debug-info
-hl-legalize-parameter
-always-inline,InlineThreshold=2294967296,InsertLifetime=t
-hlsl-dxil-cleanup-addrspacecast
-hl-preprocess
-hl-dfe
-static-global-to-alloca
-hl-expand-store-intrinsics
-scalarrepl-param-hlsl
-hlmatrixlower

< removed others to make this example shorter>
```

```c++
// Example of passing a custom passes list and calling the optimizer

com_ptr<IDxcOperationResult> compResult;
check_hresult(compiler->Compile(
    &sourceBuffer,
    arguments.data(),
    static_cast<uint32_t>(arguments.size()),
    nullptr,
    IID_PPV_ARGS(compResult.put())));

com_ptr<IDxcBlob> objectData;
check_hresult(compResult->GetResult(objectData.put()));

const wchar_t* thePasses[] = {
    L"-opt-mod-passes",
    L"-tti"
};

com_ptr<IDxcBlob> optimizedResult;
check_hresult(optimizer->RunOptimizer(
    objectData.get(),
    thePasses,
    _countof(thePasses),
    optimizedResult.put(), nullptr));
```

### Inspecting reflection data and working with DXIL containers

```c++
com_ptr<IDxcResult> compileResult; // Obtained by calling Compile()

// Get reflection data with ID3D12ShaderReflection
if (compileResult->HasOutput(DXC_OUT_REFLECTION)) {
    com_ptr<IDxcBlob> reflectionData;
    check_hresult(compileResult->GetOutput(
      DXC_OUT_REFLECTION, IID_PPV_ARGS(reflectionData.put()), nullptr));
    if (reflectionData) {
        DxcBuffer reflectionBuffer;
        reflectionBuffer.Ptr = reflectionData->GetBufferPointer();
        reflectionBuffer.Size = reflectionData->GetBufferSize();
        reflectionBuffer.Encoding = 0;
        com_ptr<ID3D12ShaderReflection> shaderReflection;
        check_hresult(utils->CreateReflection(
          &reflectionBuffer, IID_PPV_ARGS(shaderReflection.put())));

        // Get shader description from reflection information
        D3D12_SHADER_DESC desc{};
        check_hresult(shaderReflection->GetDesc(&desc));
    } else {
        // No reflection data found
    }
}

// Get DXIL container reflection data
if (compileResult->HasOutput(DXC_OUT_OBJECT)) {
    com_ptr<IDxcBlob> objectData;
    check_hresult(compileResult->GetOutput(
      DXC_OUT_OBJECT, IID_PPV_ARGS(objectData.put()), nullptr));

    com_ptr<IDxcContainerReflection> containerReflection;
    check_hresult(DxcCreateInstance(
      CLSID_DxcContainerReflection, IID_PPV_ARGS(containerReflection.put())));
    check_hresult(containerReflection->Load(objectData.get()));

    // DXIL Container reflection data is ready to be accessed
} else {
    // No compiler object data found
}

```

## Architecture
This section defines the public contracts for API implementers and clients.
[Proposal 0005](0005-inproc-outofproc-compiler-api-support.md) establishes
out-of-process execution. [Proposal 0012](0012-outofproc-compiler-api-architecture.md)
defines worker processes, IPC, deployment, and host filesystem access.

### Library and driver boundaries

The public interface uses portable C declarations and POSIX-style explicit
lifetime management. It must not require POSIX types or facilities on Windows.
Public strings and source text use UTF-8 `char` sequences.
Binary buffers use explicit byte counts and do not imply an encoding or null terminator.

The API library is dynamically loaded. Its compiler server is located relative
to that library, not through the working directory or `PATH`.
The exact LLVM build target and installation layout remain implementation-plan
decisions. Library and protocol versions require compatibility checks before work
is dispatched.

Execution is independent of driver argument handling. Driver-specific builders
produce immutable requests for supported modes, including Clang and DXC modes.
Builders accept argument arrays rather than shell command strings.
Requests include an explicit virtual working directory, input filenames, target,
and relevant environment settings. Driver defaults must not silently inherit
mutable host process state.

The abstraction supports additional compiler drivers through adapters.
An arbitrary external executable cannot satisfy the contract without implementing
the server protocol, filesystem mediation, and output capture.

### Instances, requests, and jobs

An instance selects configuration, filesystem providers, and a process pool.
Instances are thread-safe. Pool worker limits, queue limits, and shutdown policy
are configurable. Exact defaults are listed under [open decisions](#open-decisions).

A request describes one compilation and is immutable after construction.
A job retains the request and all resources needed for execution.
Arguments and filenames are copied during request construction.
Input contents are copied or retained through explicit buffer ownership hooks.
Submission never leaves untracked pointers into temporary caller storage.

A job is a reference-counted C future. It supports polling, timed waiting,
cancellation, and result acquisition from multiple threads.
Synchronous compilation uses the same submission and waiting path.
Every job receives a nonzero cookie before submission. Cookies are unique within
the loaded API library's lifetime and are not reused after job destruction.
Cookies identify jobs in diagnostics and IPC. They do not own resources or
replace retained job handles.

The lifecycle is:

```text
created -> queued -> running -> completed
   |          |         |
   +----------+---------+----> canceled
   |
   +------------------------> submission failed
```

A completed job carries success or failure status, including worker crashes.
Each job accepts one submission attempt. Repeated submission returns an error
without replacing the original status or result.
Queue admission failure resolves the existing job as submission failed.
Failure to allocate a job returns an error without a handle or cookie.
No error-reporting path requires allocating a result object.

### API outline

The following declarations describe the lifecycle, not a frozen ABI.
Request builders, filesystem provider configuration, and instance configuration
require follow-up declarations before header stabilization.

```c
#include <stddef.h>
#include <stdint.h>

typedef struct CompilerLibraryInstanceImpl *CompilerLibraryInstance;
typedef struct CompilerLibraryRequestImpl *CompilerLibraryRequest;
typedef struct CompilerLibraryJobImpl *CompilerLibraryJob;
typedef uint64_t CompilerLibraryCookie;

typedef enum CompilerLibraryErrorCode {
  CompilerLibraryError_Success = 0,
  CompilerLibraryError_Failure = 1,
  CompilerLibraryError_Busy = 2,
  CompilerLibraryError_Canceled = 3,
  CompilerLibraryError_InvalidArguments = 4,
  CompilerLibraryError_WaitTimeout = 6,
  CompilerLibraryError_OutOfMemory = 7,
  CompilerLibraryError_QueueFull = 8,
  CompilerLibraryError_WorkerCrashed = 9
} CompilerLibraryErrorCode;

#define CompilerLibraryInfiniteTimeout UINT32_MAX

typedef uint32_t CompilerLibraryOutputKind;
enum {
  CompilerLibraryOutput_Object = 1,
  CompilerLibraryOutput_Diagnostics = 2,
  CompilerLibraryOutput_Stdout = 3,
  CompilerLibraryOutput_Stderr = 4,
  CompilerLibraryOutput_Debug = 5,
  CompilerLibraryOutput_Reflection = 6,
  CompilerLibraryOutput_Dependencies = 7,
  CompilerLibraryOutput_Other = 8
};

typedef struct CompilerLibraryOutput {
  size_t struct_size;
  CompilerLibraryOutputKind kind;
  const char *name;
  const void *data;
  size_t size_bytes;
  const struct CompilerLibraryOutput *next;
} CompilerLibraryOutput;

typedef struct CompilerLibraryResult {
  size_t struct_size;
  CompilerLibraryErrorCode error_code;
  CompilerLibraryCookie operation_cookie;
  const CompilerLibraryOutput *outputs;
} CompilerLibraryResult;

CompilerLibraryErrorCode clang_createCompilerLibraryJob(
    CompilerLibraryInstance instance, CompilerLibraryJob *job);
CompilerLibraryCookie clang_getCompilerLibraryJobCookie(CompilerLibraryJob job);
CompilerLibraryErrorCode clang_submitCompilerLibraryJob(
    CompilerLibraryJob job, CompilerLibraryRequest request);
CompilerLibraryErrorCode clang_waitForCompilerLibraryJob(
    CompilerLibraryJob job, uint32_t timeout_ms);
CompilerLibraryErrorCode clang_getCompilerLibraryJobStatus(CompilerLibraryJob job);
CompilerLibraryErrorCode clang_cancelCompilerLibraryJob(CompilerLibraryJob job);
CompilerLibraryErrorCode clang_drainCompilerLibraryJob(
    CompilerLibraryJob job, uint32_t timeout_ms);
CompilerLibraryErrorCode clang_getCompilerLibraryResult(
    CompilerLibraryJob job, CompilerLibraryResult **result);
void clang_retainCompilerLibraryJob(CompilerLibraryJob job);
void clang_disposeCompilerLibraryJob(CompilerLibraryJob job);
void clang_disposeCompilerLibraryResult(CompilerLibraryResult *result);
```

Public headers require C++ linkage guards and platform export declarations.
Extensible structures use `struct_size`. Existing field offsets and numeric
values remain stable within an ABI version. Clients must tolerate unknown output
kinds and skip unrecognized components. Version negotiation rejects incompatible
layouts instead of guessing compatibility.

### Status and result ownership

Submission returns admission status, not compilation status.
Waiting returns success after any terminal state, including compilation failure.
A zero timeout polls. A timeout does not cancel the job.
Job status returns `Busy` before resolution and the final error code afterward.
API misuse returns `InvalidArguments` without dereferencing null output pointers.

Result acquisition returns `Busy` before resolution. After resolution, acquisition
returns success and an optional result, independently of the job's final status.
The function initializes a valid output pointer to null on every call.
Each nonnull result acquires an independent reference to immutable result storage.
Repeated acquisition is supported. A null result means no extended feedback is
available, not that compilation succeeded. The job status remains authoritative.

A result owns its complete linked list, names, and output buffers.
Multiple components can have the same kind. Names distinguish emitted artifacts.
An unnamed component has a null name. Counts exclude any optional null terminator.
Text components use UTF-8, but callers must use byte counts rather than assume
null termination. Binary artifacts are returned unchanged.
Clients must not mutate or individually free components.
Releasing the result releases its reference to all attached data.
Results remain valid independently of job and instance handles.

Output is returned in memory by default. Host-side helpers can materialize selected
components to caller-approved paths. Workers never write those paths directly.
Cancellation cannot undo host writes that already completed.

### Buffer and callback ownership

Retained input buffers use a data pointer, byte count, user data, and release callback:

```c
typedef void (*CompilerLibraryReleaseBuffer)(
    void *user_data, const void *data, size_t size_bytes);

typedef struct CompilerLibraryBuffer {
  size_t struct_size;
  const void *data;
  size_t size_bytes;
  void *user_data;
  CompilerLibraryReleaseBuffer release;
} CompilerLibraryBuffer;
```

Copy operations do not transfer ownership and do not invoke release callbacks.
Retain operations explicitly accept ownership of one buffer reference on success.
On rejection, ownership stays with the caller. A nonnull release callback is
required for retained buffers, including empty buffers.
Buffer contents remain immutable until release.
The release callback runs exactly once after the last library use of that reference.
This includes submission failure, cancellation, worker failure, and cache eviction.
A cache retaining a buffer also retains its release obligation.
IPC transfer does not transfer a caller pointer into the worker process.

Filesystem providers carry user data and explicit retain/release hooks for provider
state. The library retains that state before accepting asynchronous work.
There are no guarantees about callback threads, ordering across jobs, or concurrency.
Clients must synchronize their callback state. Library locks must not span user
callback execution. Callbacks cannot block on their own job's completion or drain.
The scheduling and deadlock rules for submitting dependent jobs need explicit tests.

### Cancellation and shutdown

Cancellation stops further application-work callback dispatch for the job and drops
late worker outputs. Already-dispatched callbacks can finish.
Release callbacks are mandatory cleanup and are never suppressed.
Cancellation races with completion. The first terminal transition wins.
Cancellation of a terminal job does not revoke already-acquired results.

Cancellation returns without waiting for dispatched callbacks.
Drain waits for terminal status, completion of dispatched callbacks, and cleanup
of job-owned provider references. After drain, the job issues no further work callbacks.
Buffers retained by an independent cache can outlive drain.
Their release callbacks therefore require buffer-specific state with sufficient lifetime.

Instance shutdown stops admission, requests cancellation, and drains associated jobs.
Wait operations must continue to resolve during shutdown.
Instance configuration selects explicit or last-reference shutdown behavior.
The implementation must retain internal instance state while jobs still require it.
Callers must retain handles across concurrent API calls.
Releasing a handle is not permission to destroy another thread's reference.
Worker termination strategy and bounded shutdown behavior remain open decisions.

### Filesystem access and include handling

The server uses a VFS and queries the host for compilation filesystem operations.
Host access supports explicit in-memory mappings, custom filesystem providers,
and an optional standard disk-backed provider. No disk fallback is implicit.
Generated sources and disk files can participate in the same virtual namespace.
Every in-memory source has a virtual filename for diagnostics and relative includes.

The recommended composition is explicit mappings, custom providers, then optional
host disk access. Final provider ordering remains configurable and requires review.
Providers distinguish found, not found, denied, and I/O failure.
Only not found permits fallback to the next provider.
Metadata, file contents, directory operations, and file identity must agree.
The implementation uses Clang's existing search rules rather than duplicating them
in host callbacks.

LLVM VFS receives path operations, not necessarily the spelling from an include
directive. Paths can be relative or resolved search candidates.
A provider can map these virtual paths to arbitrary buffers without accessing disk.
Stable file identity is required for include guards, `#pragma once`, and aliases.

A separate include-spelling adapter remains an option, not the VFS callback contract.
Such an adapter needs the include name after macro expansion, including-file context,
quote/angle information, and a resulting virtual file identity.
Its semantics must cover `__has_include`, nested relative includes, and `#include_next`.
The existing preprocessor notification callback is not a content-resolution interface.

API filenames use UTF-8. Native filenames without a UTF-8 representation require
an explicit mapping policy before platform support is declared complete.
Case sensitivity, separators, aliases, and virtual working directories require a
defined namespace policy. Process-wide `chdir` is not part of request execution.

### Cache options

Caching is host-managed and independent of direct worker filesystem access.
The implementation plan separates three cache scopes:

| Cache | Contents | Consistency contract |
| --- | --- | --- |
| Per-job lookup cache | Observed metadata, contents, identities, and missing paths | Repeated accesses observe pinned versions within that job. |
| Shared content cache | Immutable buffers indexed by digest | Path mappings require provider identity and revision information. |
| Compilation-result cache | Complete result components and dependency observations | Keys include compiler identity, driver mode, arguments, environment, and dependency resolution. |

Per-job pinning does not provide an atomic filesystem snapshot.
An immutable input manifest is an optional stronger model for reproducible builds.
Persistent filesystem-backed caches live in the host and use configurable storage
limits and eviction. Their contents are not automatically trusted as current inputs.
In-memory overrides take precedence over cached disk mappings.
Shared caches cannot reuse entries across unrelated provider namespaces.
Missing-path entries need revision-based invalidation because new files can change
include search results. Content hashes alone cannot validate a compilation-result cache.
Persistent and compilation-result caches are follow-up phases, not initial API prerequisites.

### Lifecycle example

The caller supplies an instance and an immutable request built through driver-specific
APIs. This example handles submission failure and optional feedback without assuming
a result exists. Artifact consumers receive borrowed data valid until result release.

```c
CompilerLibraryErrorCode compile_request(
    CompilerLibraryInstance instance, CompilerLibraryRequest request,
    void (*consume_output)(const char *name, const void *data, size_t size_bytes)) {
  CompilerLibraryJob job = NULL;
  CompilerLibraryResult *result = NULL;
  CompilerLibraryErrorCode status = clang_createCompilerLibraryJob(instance, &job);
  if (status != CompilerLibraryError_Success)
    return status;

  status = clang_submitCompilerLibraryJob(job, request);
  if (status == CompilerLibraryError_Success)
    status = clang_waitForCompilerLibraryJob(job, CompilerLibraryInfiniteTimeout);

  if (status == CompilerLibraryError_Success)
    status = clang_getCompilerLibraryJobStatus(job);

  CompilerLibraryErrorCode result_status = clang_getCompilerLibraryResult(job, &result);
  if (result_status == CompilerLibraryError_Success && result != NULL) {
    for (const CompilerLibraryOutput *output = result->outputs;
         output != NULL; output = output->next) {
      if (status == CompilerLibraryError_Success &&
          output->kind == CompilerLibraryOutput_Object && consume_output != NULL)
        consume_output(output->name, output->data, output->size_bytes);
    }
  }

  clang_disposeCompilerLibraryResult(result);
  clang_disposeCompilerLibraryJob(job);
  return status;
}
```

Disposal accepts null handles. This example consumes successful object outputs only.
Clients can also inspect diagnostic components after submission or compilation failure.
Request construction examples must be added after builder and provider declarations
are specified. The historical DXC examples above are not tests of this API.

### Open decisions

The implementation plan must assign owners and acceptance criteria for these choices:

* LLVM library target, public header location, export naming, and installation layout.
* ABI negotiation, minimum C version, and complete configuration and builder declarations.
* Driver mode identifiers, supported initial modes, and environment allowlists.
* Provider ordering, namespace rules, revision tokens, and include-spelling adapter scope.
* Pool sharing, default worker and queue limits, and configurable instance shutdown policies.
* Cancellation dispatch synchronization, worker termination, and drain timeout behavior.
* Persistent cache durability, invalidation, and cross-process coordination.

### Implementation sequence and acceptance criteria

1. Define the C header and driver request builders. Compile header and lifecycle examples as C and C++ on supported platforms.
2. Implement jobs, cookies, status, and result ownership without workers. Test admission failure, null feedback, repeated acquisition, and concurrent waiters.
3. Implement a compatible server handshake and bounded worker pool. Test launch failure, queue saturation, worker crashes, and replacement.
4. Implement host VFS providers and retained buffers. Test generated sources, disk access, denied fallback, nested includes, and exactly-once release.
5. Implement output capture, cancellation, drain, and shutdown. Test callback races, late-output rejection, independent result lifetimes, and leak-free cleanup.
6. Add per-job caching and instrument filesystem access. Test version pinning, missing paths, provider isolation, and absence of direct worker compilation I/O.
7. Evaluate shared and persistent caches using measured IPC costs. Specify invalidation before enabling cross-job reuse.

## Resources

* [DXC Api](https://learn.microsoft.com/en-us/windows/win32/api/dxcapi/)
* [ID3D12ShaderReflection](https://learn.microsoft.com/en-us/windows/win32/api/d3d12shader/nn-d3d12shader-id3d12shaderreflection)

## Acknowledgments

[Chris Bieneman](https://github.com/llvm-beanz)
