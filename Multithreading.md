Right now **all access to Castle Game Engine API must happen from the same thread**.

Many other libraries, including Lazarus LCL, or Unity3d API, have the same limitation, so it's probably reasonable for now for us :)

The most usual use-case for multi-threading in games is to have smooth rendering (of loading screen, or even of the interactive game) while at the same time loading some resources to GPU. Alas, it isn't possible now using Castle Game Engine. Asynchronous loading will be possible some day (requires renderer capable of multi-threading, like Vulkan), although probably using asynchronous calls instead of allowing to use CGE from multiple threads (so you will still be required to call all CGE from main thread, however we will expose methods like `PrepareResourcesAsynchronously` that call some callback in main thread when loading finished; such implementation allows greater flexibility for the engine, and it is also in practice safer for users -- using threads is *hard* to do correctly, without making any mistakes in data access, that result in very-rare-but-possible-and-painful-to-debug crashes).

Notes about parallelism already possible/done in CGE:

- Some parallelism is already happening, by rendering done in parallel (which is hidden from us by OpenGL), audio playing in parallel (which is hidden from us by OpenAL), some physics processing done in parallel (which is hidden from us by Kraft), and downloading in the background (which is hidden from us by `TCastleDownload`).

- You can also of course use threads (e.g. through Pascal's `TThread`, `threadvar` and other constructs) to do your own work, e.g. calculating something or loading files from disk to a stream. FPC standard library is thread-safe, in the sense that you can use e.g. one `TFileStream` in one thread, another `TFileStream` in another thread, without any need to synchronize (but remember they must be different `TFileStream` instances). Just make sure to synchronize (i.e. call from the main thread) the place where you pass these `TFileStream` contents to CGE. 

Some reasons why CGE API is not thread-safe:

- All OpenGL(ES) commands must be done from the same thread anyway. This is a limitation of OpenGL.

    So to e.g. load textures *to GPU* while doing a smooth rendering from another thread, we would need to implement another renderer some day. E.g. Vulkan allows to use multi-threading ( https://www.khronos.org/registry/vulkan/specs/1.0/html/vkspec.html#fundamentals-threadingbehavior , https://developer.nvidia.com/sites/default/files/akamai/gameworks/blog/munich/mschott_vulkan_multi_threading.pdf , https://www.reddit.com/r/vulkan/comments/52aodq/multithreading_in_vulkan_where_should_i_start/ ). Although the burden of protecting multi-thread access in Vulkan lies in the hands of user, so it's not something trivial to take advantage of anyway, but at least it becomes possible.

- Right now, some engine code uses global caches (for texture/audio data, for X3D prototypes, and much more). These would need to be reworked to be thread-safe (so, more complicated code and possibly a little slower) or be separate per thread (so, less caching -> less gains).

- Note that the CGE will probably never be thread-safe in the sense that "you can access *anything* from multiple threads simultaneously". This would require a lot of safeguards and code complications, more than we can realistically maintain. The best we can get (but even this is far future) is some clear separation, e.g. being able to use classes like `TCastleScene`, `TDrawableImage` from separate threads, but only if you use different instances of them. Although I'm leaning more toward only having specific operations asynchronous, like `PrepareResourcesAsynchronously`, thus "hiding" threads in simple (but more limited, but also easier to implement) API.
