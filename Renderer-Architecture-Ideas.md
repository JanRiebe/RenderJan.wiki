Each pixel casts out a ray.
* If this ray hits an object,
    ** a ray to each light source is casted.
        *** If there is no geometry in the way to the light,
            **** a reference to the light and a factor for that light are stored for the camera pixel.
            **** The factor depends on the surface/shader of the object hit and the angle between the object normal and the ray to the light.
            ****If a reference to this light has already been stored the factor is simply added to the preexisting one.
        ***If there is geometry in the way,
            ****The ray and hitpoint to that geometry are stored in a tree structure to be visited on the next recursion.
            ****Once the next recurion happens a ray is cast from there to every light source, just like before.
            ****This recusion happens until the specified recursion depth is reached or the render is terminated.
    **A specified number of random samples (can be 0) is also cast into the scene on every recursion.
        ***If a random sample hits an object this becomes the basis for a whole new branch of rays.
            ****In the case where this object is a light source it's value is simply used.
        ***If it doesn't hit an object, it's value is looked up from a background texture or color value, depending on it's angle.
If a primary ray doesn't hit an object, it's value is looked up from a background texture or color value, depending on it's angle, and will have an alpha value of 0.


*Surfaces define how may rays will be cast down the line.
    **For this it can have different shader components. They can be added together.
        ***If a surface is an emmiter, no further rays will be casted and instead it's value will be used directly.
        ***If a surface is simple reflective it will only send a single ray.
        ***If a surface is simple diffuse it will only send rays to lights.
        ***If a surface is complex it will send random samples into the scene.
            ****It's roughness will define how many rays are cast and in what angle and falloff.


*Deeper recursions might use simpler shaders.
    **For example a complex surface with a high roughness migth just use a simple diffuse shader if it is hit by a ray that has been bounced twice before (so during the third recursion).
    **Or a complex surface with a low roughness might use a simple reflective.
    **The depth after which recursion this happens can be specified globally or specifically for a material.
        ***If it is specified in the material, it overwrites the global value for this material.


*Photon Mapping
    **A grid of photons is mapped onto geometry.
    **The points where they hit are further on treated as light sources by the simple diffuse shader. 
    **Their intensity and direction are defined by the orginal light source's intensity and direction and the surfaces normal and albeido.
    **The camera pixel is still saving a reference to the original light and not the photon.