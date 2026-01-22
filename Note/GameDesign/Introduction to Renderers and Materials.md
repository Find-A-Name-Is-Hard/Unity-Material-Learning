# Introduction to Renderers and Materials
## Mesh Filter
Mesh Filter manages the Mesh
Mesh refers to the geometric structure data of a model, mainly containing:
- Vertices: Points in space
- Edges: Connections between vertices
- Triangles / Faces: Triangle faces composed of vertices
- Normals: Determine lighting direction
- UV (Texture Coordinates): Tell the texture how to be applied

Regarding normals, there are two modes:
- Flat Shading: Hard edges, each face has only one normal, the entire model looks very angular
- Smooth Shading: Soft edges, each vertex has one normal, the GPU interpolates vertex normals inside the triangle face, thus obtaining continuously varying normals for each pixel, which tells subsequent calculations which different directions to scatter light, producing different degrees of brightness and darkness. To the human eye, if the brightness varies, the surface appears "curved"
![2b010a0af2cb5d318dadb9ee3848231c.png](../_resources/2b010a0af2cb5d318dadb9ee3848231c.png)

## Mesh Renderer
Responsible for the visual effects of the model, selecting materials, lighting, and shadows

## Renderer Pipeline
Render refers to the process of converting a 3D scene into a 2D image
Different Renderer Pipelines use different methods to convert 3D to 2D
Unity's commonly used pipelines are URP and HDRP. The former has good performance optimization and is suitable for mobile platforms, while the latter has better visual quality and is suitable for PC and users familiar with rendering

## Shader
### Introduction
Responsible for two types of tasks:
- Fragment Shading
Responsible for coloring each pixel of each face
- Vertex Shading
Responsible for moving vertices, thus causing faces to change

### Physically Based Shaders and Rendering (PBR)
Has two parts:
- Lighting
Defined through brightness, color, and range
- Surface
Defines color, reflectivity, and other properties that affect light through materials
The shader considers both parts to calculate surface light reflection effects

### Relationship between Render Pipeline, Shader, Material, and Mesh
Renderer Pipeline determines how Shaders are written
Shader defines rules, similar to abstract classes or components in C#
Material defines implementation, similar to dragging a shader as a component into the inspector, deciding which parameters, colors, and texture images to use
Mesh is geometric data
Mesh Renderer considers material and mesh geometry to decide how and when to send data to the GPU

### Some Naming Conventions
Lit means responsive to lighting, Unlit means non-responsive

## Materials
### Some Optical Knowledge
The dominant wavelength of light determines the object's color, and amplitude determines light intensity. If multiple light waves overlap, the dominant wavelength becomes less prominent, and the object's color shifts toward white. When light hits an object, there are three possibilities: reflection, transmission, and absorption.

After an object is illuminated, light can be absorbed, transmitted, or reflected (which makes the object a light source itself). The reflected light determines the object's color. In detail:
- If it's a non-metal, light enters the object's interior, some wavelengths are absorbed, some wavelengths are reflected, and the color is the diffuse reflected light. Diffuse reflected light has chaotic directions, causing more overlap between light rays, and overlapping light tends toward white
- If it's a metal, it has almost no diffuse reflection. Some wavelengths enter the object's interior and are absorbed, some wavelengths are specularly reflected at the surface. A metal's color is the specularly reflected light. Because specular reflection essentially returns light along its original path, there's much less overlap between light rays, so the color won't be very white and tends to be darker

Additionally, whether the reflected image is blurry depends on surface smoothness. If the surface has significant irregularities, even specular reflection cannot maintain all reflected light going in the same direction, thus the reflection is blurry

### URP Lit Parameters
#### Specular Workflow
In reality, when light hits an object, some is specularly reflected at the surface, and some undergoes diffuse reflection inside. This workflow simulates this situation, dividing reflected light into two channels: a diffuse channel and a specular channel. The Metal/Specularity value indicates how much light goes through the diffuse channel versus the specular channel

- Base Map
The object's basic color. RGB can be viewed as the result of wavelength and amplitude. In HSV, H indicates the main reflected wavelength; S indicates how much other wavelengths are mixed in (lower S means more light from other wavelengths); V indicates the reflected light intensity. Base Map only controls diffuse reflection color, not specular reflection color
- Specular Map
The object's reflection color
- Smoothness
For non-metals, more specular reflection means more highlights, and clearer highlights
For metals, stronger specular reflection means clearer reflections and highlights

In this workflow, sometimes Specular and Base colors blend with each other, sometimes they completely override each other. Similar to reality, this depends on whose energy is stronger between diffuse and specular reflection. Generally, high S or high V Specular, or high smoothness situations will have specular energy overpower the base map

#### Metal Workflow
Simplified metallic material, but the process producing the effect differs from reality
- Specularity / Metal
This single parameter simply distinguishes between metal and non-metal effects. 0 is non-metal, 1 is metal (image below: left 0, right 1)
![f2260cb7a581e0d42313d306a702c6d8.png](../_resources/f2260cb7a581e0d42313d306a702c6d8.png)![93ebd2d43a2cb6c91231fdc56d88c6f2.png](../_resources/93ebd2d43a2cb6c91231fdc56d88c6f2.png)
- Base Map / Albedo / Diffuse Map
The object's basic color. In this mode, the base map affects the reflected light color when specularity is high
- Smoothness
Assuming AO is 1, what kind of thing the reflected environment light should form (highlight or light source appearance)
For non-metals, more specular reflection means more highlights, and clearer highlights
For metals, stronger specular reflection means clearer reflections and highlights
![120146e7bdb9bbf28e92800a378bb455.png](../_resources/120146e7bdb9bbf28e92800a378bb455.png)![9932a85b4baf6ef03f89bc7b8005cfb0.png](../_resources/9932a85b4baf6ef03f89bc7b8005cfb0.png)
![a119d63ac680833576b8ebc1b8747bcc.png](../_resources/a119d63ac680833576b8ebc1b8747bcc.png)![1a8ab69210f94e9f52a1a77db2edfb61.png](../_resources/1a8ab69210f94e9f52a1a77db2edfb61.png)

#### Other Parameters
##### Surface Options
- Surface Type
Opaque / Transparent
After enabling transparent, remember to lower the base alpha and change render face to both
- Preserve Specular Light
Whether to forcibly preserve highlights, used when highlights disappear due to overly strong normal maps
- Alpha Clipping
Hides all parts of the base map below the specified alpha

##### Surface Input
- Base Map Texture
Usually a color texture, since it provides color
- Metal / Specularity Texture
Usually black and white, white is 1, black is 0
- Roughness / Smoothness
Usually also black and white, white 1, black 0
- AO / Occlusion / Their Textures
Controls whether a pixel is allowed to reflect environment light. After allowing, smoothness determines whether to reflect highlights or light source appearance, and their clarity
0 means no environment light reflection allowed, 1 means allowed
Textures are usually mostly white, with small occluded areas painted black
- Emission
Controls glow
- Tiling
Texture UV coordinates / Tiling X,Y coordinates = actual position in UV
e.g., tiling 0.5 0.5, the texture position 1 actually goes to 2, appearing as if the texture is magnified by 2x. Also, since only UV 0-1 content is displayed, texture at 1-2 is ignored
If 2,2, the texture position 1 actually goes to 1/2, appearing as if the texture is shrunk. Also, since UV 0-1 must have content, the texture is duplicated, now having four half-sized textures in one UV
- Offset
Affects the texture's starting position

### Details Input
For placing textures with minor variations. Quickly change some details without modifying the main texture
- Base Map
Colors overlay using some mathematical formula
- Normal Map
A second normal map, used to add more surface texture detail
![a2c7eb470c08ae553d8266d540742cd6.png](../_resources/a2c7eb470c08ae553d8266d540742cd6.png)![c8b0bc08790ec1ec441f4e2b4e206b1d.png](../_resources/c8b0bc08790ec1ec441f4e2b4e206b1d.png)

### Fixing Material Menu
Batch operation:
Window > Rendering > Render Pipeline Converter
Single material:
Select material, then Edit > Rendering > Materials > Convert Selected Built-in Materials to URP.

## Texture
### Classification
Solid Texture: e.g., Base Map
Material Texture: e.g., Normal Map

### UV Coordinates
Each point in UV coordinates corresponds to a point on the 3D model
Used to convert each point of a 2D texture onto the 3D model

### Tiled Textures
Textures designed for continuous repetition and tiling. Some textures have seamless processing, making the tiling unnoticeable
![61b76f92f81d1b97bd7298e55a1f00e6.png](../_resources/61b76f92f81d1b97bd7298e55a1f00e6.png)

### Bump Map
Generally divided into height map or normal map
#### Normal Map
Makes reflected light from different areas shoot in different directions, giving the impression that the surface isn't flat
#### Height Map
The texture records virtual height H for each pixel, with strength I adjusted in the editor
By offsetting UV, making higher areas offset further, parallax creates a sense of height
UV' = UV + (view direction.xy * height value * strength)

## Shader Graph Introduction
### Interface
![d381789c0e2e1390b3a68cedd617f832.png](../_resources/d381789c0e2e1390b3a68cedd617f832.png)
1. Save
2. Blackboard, where you can add variables. These variables can have their values adjusted when writing materials externally. These variables are for artists to use
3. Main editing interface, right-click/space to add nodes
4. Material preview with default variables
5. Node inspector
6. URP exposed end nodes. The purpose of using the graph is to calculate various values to provide to these properties

### Common Nodes

#### Basic Nodes

**Time**
- Time
- Sine Time
- Cosine Time

**Property**
- Color
- Vector1
- Vector2
- Vector3
- Vector4
- Texture2D
- Boolean
- Sampler State

**Screen Position**
- Screen Position
Gets screen space coordinates
Uses:
	- Screen effects
	- UI Shader

Screen space gradient
---

#### Texture Related

**Sample Texture 2D**
- RGBA Output
- Used for Albedo / Mask / Normal

**Normal Unpack**
- Normal map unpacking
- Outputs Tangent Space Normal

---

#### Math Nodes

**Basic Operations**
- Add
- Subtract
- Multiply
- Divide
- One Minus
- Power
- Clamp
- Saturate (Clamp to 0~1)

**Interpolation / Range**
- Lerp: Blend two values A + (B-A) * T = (1-T)*A + TB, T=0 outputs A, =1 outputs B
- Smoothstep
- Step
	- Used as mask
	- In > Edge, output 1, otherwise 0

**Trigonometric Functions**
- Sine
- Cosine
- Tangent

---

#### Vector Related

**Vector Operations**
- Normalize
- Dot Product
- Cross Product
- Length
- Distance

---

#### Space and Coordinates

**Transform**
- Object → World
- World → View
- Tangent → World

**Position**
- Object Space
- World Space
- View Space

**Normal Vector**
- Tangent Space
- World Space
- View Space

---

#### UV Operations

**UV**
- UV0
- UV1

**Tiling And Offset**
- Tiling
- Offset

**Rotate**
- UV Rotate

**Polar Coordinates**
- Radial / Circular Effect

---

#### Lighting and Visual Effects

**Fresnel Effect**
- Edge highlight
- Rim Light

**View Direction**
- View Space Direction

---

#### Logic Control

**Branch**
- True / False branch

**Comparison**
- Equal
- Greater
- Less

---

#### Lit Output Ports

**Lit Master / Fragment**
- Base Color
- Normal
- Metallic
- Smoothness
- Emission
- Occlusion
- Alpha
- Alpha Clip Threshold
