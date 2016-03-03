### Tips and tricks

These are the things to keep in mind when exporting to ensure your model gets exported correctly:


**If your Blender mesh object has too many bones consider splitting it into different parts** - The default shader in LibGDX supports 12 bones per face. This limit can be increased in code (setting the `DefaultShader.Config.numBones` property) but if some of your faces are weighted to more than 12 bones (surpassing the default of 4 per vertex) consider splitting your mesh into multiple parts where each part's faces have at most 12 bones.

To do that you can use multiple objects or you can use multiple materials. When using multiple materials, use the "Assign" button to assign each material to part of your mesh (select the vertices that make the part and hit "assign" in the Material panel), the exporter will create a mesh part for each group of vertices assigned to a different material. 

The reason for this is that a bone is nothing more than a 4x4 matrix, meaning that each bone is composed of 16 floating point values giving a total of 192 floats for 12 bones. On a GPU there is a limited number of floats that can be stored per render pass - it varies depending of the GPU but to give an example the PowerVR SGX supports 512 floats on the vertex shader. Bottom line, try to keep the number of bones per object low. More info on the matter [can be found here](http://www.badlogicgames.com/forum/viewtopic.php?f=11&t=12910).

**Exporting normal maps** - Normal maps are textures that encode a map of normal vectors. They are used by shaders that simulate a larger level of detail than the model really has. To export normal maps correctly you need to follow the steps below:

* **Generate the normal map** - There are tutorials on how to generate normal maps with Blender.
* **Create an UV map** for the mesh that will receive the texture.
* **On the texture panel** you need to check *Normal Map* under the Image Sampling subpanel and *Normal* under the Influence panel. If you only check the option under the Influence panel a "BUMP" type of texture will be exported instead.

**Exporting animations** - First of all, the exporter will use Actions (created using the Action Editor) to export animations. Only curves assigned to bones will be exported.

LibGDX uses a linear interpolator by default to animate bones. If you use any other algorithm to interpolate curves then the exporter will generate extra keyframes to compensate for that. To avoid that set your curves to linear interpolation, that way only the keyframes you create will be exporter.

Remember to set the animation framerate and the range of the animation on the Render panel. The exporter will use these settings to calculate the keyframe times.