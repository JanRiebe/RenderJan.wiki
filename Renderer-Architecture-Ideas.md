Each pixel casts out a ray.
If this ray hits an object,
    a ray to each light source is casted.
        If there is no geometry in the way to the light,
            a reference to the light and a factor for that light are stored for the camera pixel.
            The factor depends on the surface/shader of the object hit and the angle between the object normal and the ray to the light.
            If a reference to this light has already been stored the factor is simply added to the preexisting one.
        If there is geometry in the way,
            The ray and hitpoint to that geometry are stored in a tree structure to be visited on the next recursion.
            Once the next recurion happens a ray is cast from there to every light source, just like before.
            This recusion happens until the specified recursion depth is reached or the render is terminated.
    A specified number of random samples (can be 0) is also cast into the scene on every recursion.
        If a random sample hits an object this becomes the basis for a whole new branch of rays.
        If it doesn't hit an object, it's value is looked up from a background texture or color value, depending on it's angle.
If a primary ray doesn't hit an object, it's value is looked up from a background texture or color value, depending on it's angle, and will have an alpha value of 0.