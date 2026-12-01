# glad

Glad generated bindings for OpenGL with CMake support.

| Component | Version |
|-----------|---------|
| Glad      | 2.0.8   |
| OpenGL    | <= 4.6  |
| OpenGL ES | <= 3.2  |
| CMake     | >= 3.16 |

## Extensions

OpenGL:

* GL_ARB_clip_control
* GL_ARB_color_buffer_float
* GL_ARB_debug_output
* GL_ARB_seamless_cube_map
* GL_ARB_texture_filter_anisotropic
* GL_KHR_debug

OpenGL ES:

* GL_KHR_debug

## Usage

Add a submodule to your Git repository:
```bash
git submodule add https://github.com/nitrix/glad lib/glad
```

Add to your CMakeLists.txt:
```cmake
add_subdirectory(lib/glad)
target_link_libraries(foo PRIVATE glad)
```

Include `glad/gl.h` (or `glad/gles2.h`) and load the functions once a context is current, with GLFW for example:
```c
gladLoadGL(glfwGetProcAddress);
```

An extension is there when its `GLAD_GL_*` variable is set, e.g. `GLAD_GL_ARB_clip_control`.

While the library can be used both statically or shared, if you're using it inside your own dynamic library on Windows,
you'll want to build it with its symbols exported:
```cmake
target_compile_options(glad PRIVATE -fPIC)
```

And maybe even re-exporting the symbols to the users of your dynamic library:
```cmake
target_compile_definitions(foo PRIVATE GLAD_API_CALL_EXPORT GLAD_API_CALL_EXPORT_BUILD)
target_compile_definitions(foo INTERFACE GLAD_API_CALL_EXPORT)
```

## Maintenance

[Glad](https://github.com/Dav1dde/glad) offers two convenient way to generate the bindings; either

1. Using an [online tool](https://glad.sh).
2. Using a [python script](https://github.com/Dav1dde/glad/blob/master/setup.py).

This repository is maintained manually and on a per-needed basis.

Open an issue or a pull request if you have specific needs that I missed.

## Credits

Entirely goes to the [glad generator](https://github.com/Dav1dde/glad) project.  

I made this repository for convenience only.

## License

Except for the work done by the glad authors which has [its own license](https://github.com/Dav1dde/glad/blob/master/LICENSE),
you may use this repository however you like.

See [UNLICENSE](UNLICENSE) for more information.
