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

![hierarchy](https://user-images.githubusercontent.com/10659547/163041033-7bb0def1-ab87-453d-bff0-efa234738dfd.svg)

## GLB File Format Specification




