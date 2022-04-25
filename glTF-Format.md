[[Back|3d Tiles]]

## Example From JSON File

Order is MinX, MinY, MaxX, MaxY, MinZ, MaxZ where:

* MinX & MaxX: the minimum and maximum longitude in radians
* MinY & MaxY: the minimum and maximum latitude in radians
* MinZ & MaxZ: the minimum and maximum altitude in meters

```json
"region":[-0.7853981633974483,-0.5406359802559503,0.7853981633974483,0.785398163381105,-10170.587093897164,4549.5897529535]
```

## References

* [Khronos Specification](https://www.khronos.org/registry/glTF/specs/2.0/glTF-2.0.html)

## Introduction

### Description

The glTF format was created to deliver assets for runtime applications with regards to loading and transmission.  It was designed with the following goals:

* Compact file sizes with the file description being in compact JSON with source such as geometry, textures and animation stored in binary files.
* Runtime-independence to not be tied to any specific rendering technology.
* Complete scene representation to represent entire scenes including nodes, transformations, transform hierarchy, meshes, cameras and animations.
* Extensibility to enable general and vendor specific extensions for things like geometry and texture compression.

The glTF format does not address the following:

* The binary data is streamable and the buffers allows for incrementation fetching but that is the limit of its streamable constructs.
* The files do not maintain authoring information to reduce the file size.
* It is not intentionally human-readable.

### Basics

A glTF asset can be composed of multiple files with the JSON .gltf (or binary .glb) file containing the scene information while binary (.bin) files contain buffer based data such as geometry and animation. Image files (.jpg or .png) contain texture images.

The binary and image data can be embedded in the .gltk file or in a separate .glb file.

### URIs

Files external to the .gltk are refernced by URI or IRIs.     

## Concepts

## General

![hierarchy](https://user-images.githubusercontent.com/10659547/163041033-7bb0def1-ab87-453d-bff0-efa234738dfd.svg)

## Asset

Each glTF asset is required to have an _asset_ property with at least a _version_ tag.  The _asset_ can also be used store additional metadata such as a copyright. 

## Indices and Names

Data / references are stored within their arrays and then referenced by an index when contained in another JSON structure.  For example _buffer_ objects are stored in an array and then a _bufferView_ refers to a buffer as the key value pair _buffer_ : indexValue.

## Coordinate Systems and Units

The glTF format uses a right-handed coordinate system with +Y as up, +Z as forward and -X as right. The linear distances are in meters, all angles are in radians and positive rotation is counterclockwise. 

## Scenes

### Overview

A scene is the representation of a scene graph. The _scenes_ array contains the scene objects which all reference a singles _nodes_ array.  A single scene can reference multiple parent nodes.   

### Nodes and Hierarchy

Nodes are used to define a scene graph.  The _nodes_ array contains all the node object for the scenes. The section below shows how a hierarchy is defined through the use of the _children_ array.  The parent nodes are each the root of a graph (which may only consist of the root)  

```json
{
    "nodes": [
        {
            "name": "Car",
            "children": [1, 2, 3, 4]
        },
        {
            "name": "wheel_1"
        },
        {
            "name": "wheel_2"
        },
        {
            "name": "wheel_3"
        },
        {
            "name": "wheel_4"
        }
    ]
}
```

* _camera_ : the index for the node's camera
* _children_ : the array of the node indices of the node's children  
* _skin_ : the index of the skin 
* _matrix_ : the 4x4 transformation matrix for the node 
* _mesh_ : the index to the node's mesh
* _rotation_ : the quaternion rotation for the node as 4 eleemnt array
* _scale_ : the node's scale vector as a 3 element array
* _translation_ : the node's translation vector as a 3 element array
* _weights_ : the array of weights for the morph targets
* _name_ : the user defined name
* _extensions_ : a JSON map of extensions
* _extras_ : application specific data

### Transformations

Each node can also define a local space transform which is propagated to its children.  A transform in a root node defines a global transform since is applied to all nodes within the graph.   

Transforms are stored within node as a 4 element _rotation_ array, and 3 element scale and translation arrays or as a single 16 element _matrix_ array. 

## Binary Data Storage

### Buffers and Buffer Views

#### Overview

A _buffer_ is data stored as a binary blob.  It can contain any combination of geometry, animation, skins, and images. Binary blobs can be loaded directly to a GPU.  

An asset may have any number of buffer resources and are defined in the _buffers_ array. GLB binary chunks can not exceed 32 bits in size. 

This example defines a buffer with an external reference to the binary data.  The _byteLength_ has to be smaller or equal to the size of _duck.bin_.

```json
{
   "buffers": [
       {
           "byteLength": 102040,
           "uri": "duck.bin"
       }
   ]
}
```

A _bufferView_ represents blocks of binary data which contain concatenated binary assets.  Within its array it contains references to individual buffers within the block.  

* _buffer_: the index to the buffer object in the _buffers_ array.
* _byteLength_: the size of the buffer region to read.
* _byteOffset_: the byte location in the buffer to start reading.
* _byteStride_: an optional property used with vertex attribute data to define the stride between vertices
* _target_: a integer value defining the type of data within the buffer 
  * _ARRAY_BUFFER (34962)_: contains general data 
  * _ELEMENT_ARRAY_BUFFER (34963)_: contains indices to elements within an _ARRAY_BUFFER_.  Mainly indices to vertices for triangles/quads. 
  

```json
{
    "bufferViews": [
        {
            "buffer": 0,
            "byteLength": 25272,
            "byteOffset": 0,
            "target": 34963
        },
        {
            "buffer": 0,
            "byteLength": 76768,
            "byteOffset": 25272,
            "byteStride": 32,
            "target": 34962
        }
    ]
}
```

#### GLB-stored Buffer

A GLB file will contain glTF JSON and a single internal buffer.  To reference it a buffer object without a _uri_ component must be the first element in the _buffers_ array.   

### Accessors

#### Overview

An accessor is the method used to retrieve binary data from the buffers. 

* _bufferView_: the index to the buffer view to access the binary data
* _byteOffset_: the offset within the buffer view to begin reading
* _componentType_: an enum defining the component type (if the data stores 3D vectors then this is the type of the vector element) 
* _count_: the number of elements within the data
* _min_ & _max_: the array of range of values (for scalar values each would have one element while a 3D vector would have 3 each).
* _type_: a string for the type of data stored, such as, _SCALAR_ or _VEC3_. 

#### Accessor Data Types 

* [Component Types and Types](https://www.khronos.org/registry/glTF/specs/2.0/glTF-2.0.html#accessor-data-types)

The reading size is computed by _size of(componentType) * number of elements by type * count_.    

#### Sparse Accessors

The accessor _sparse_ tag defines an object to define how a sparse data array is stored.    

#### Data Alignment

Buffer data has to be aligned based on its component type. 

## Geometry

### Meshes

A set of geometry primitives to be rendered.

* _primitive_ : the array of geometry mesh primitives
* _weights_ : the array of weights to apply to morph targets
* _name_ : the user defined name for this
* _extensions_ : the JSON object map of extensions
* _extras_ : a JSON value of application specific data

#### Mesh Primitives

The mesh primitive defines the properties of the geometry.  

* _attributes_ : the map of name of geometry attributes to the indices of their accessors
  * _POSITION_ : the vertex position data
  * _NORMAL_ : the vertex normal data
  * _TEXCOORD_0_ : the texture UV coordinates
* _material_ : the index of the material  
* _indices_ : the accessor index containing the vertex indices  
* _mode_ : an enum defining the geometry type
  * _POINTS_
  * _LINES_
  * _LINE_LOOP_
  * _LINE_STRIP_
  * _TRIANGLES_
  * _TRIANGLE_STRIP_
  * _TRIANGLE_FAN_
* _targets_ : an array of morph targets
* _extensions_ : a JSON map of extensions
* _extras_ : application specific data

## GLB File Format Specification




