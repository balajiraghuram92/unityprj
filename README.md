# OpenGL Tutorial Project

This is a basic OpenGL project setup with GLFW, GLEW, and GLM.

## Project Structure
```
.
├── CMakeLists.txt          # CMake build configuration
├── src/
│   └── main.cpp            # Main application code
├── shaders/
│   ├── vertex.glsl         # Vertex shader
│   └── fragment.glsl       # Fragment shader
└── build/                  # Build directory (generated)
```

## Building the Project

### First Time Setup:
```bash
cd /home/raghuram/Documents/opengl
mkdir -p build
cd build
cmake ..
make
```

### Running:
```bash
./opengl_app
```

### Rebuilding after code changes:
```bash
cd build
make
./opengl_app
```

## Project Features
- GLFW for window management
- GLEW for OpenGL extension loading
- GLM for math operations
- Shader compilation and linking
- Basic triangle rendering with vertex colors

## Keyboard Controls
- Press **ESC** to close the window

## What This Program Does
Displays a colored triangle (red, green, blue vertices) using:
- Vertex and Fragment shaders
- Vertex Array Objects (VAO)
- Vertex Buffer Objects (VBO)
- Shader program pipeline

## Next Steps
You can now:
1. Modify the triangle shape by changing vertices in `main.cpp`
2. Update colors in the vertex data
3. Add transformations using GLM (rotation, scaling, translation)
4. Add more shaders and objects
5. Implement lighting, textures, and 3D models


# Basic OpenGL Traingle creation:

# Program
#include <GL/glew.h>
#include <GLFW/glfw3.h>
#include <glm/glm.hpp>
#include <glm/gtc/matrix_transform.hpp>
#include <glm/gtc/type_ptr.hpp>
#include <iostream>
#include <fstream>
#include <sstream>

// Function to read shader file
std::string readShaderFile(const char *filePath)
{
    std::ifstream file(filePath);
    if (!file.is_open())
    {
        std::cerr << "Error: Could not open shader file: " << filePath << std::endl;
        return "";
    }
    std::stringstream buffer;
    buffer << file.rdbuf();
    return buffer.str();
}

// Function to compile shader
GLuint compileShader(const char *filePath, GLenum shaderType)
{
    std::string shaderSource = readShaderFile(filePath);
    const char *source = shaderSource.c_str();

    GLuint shader = glCreateShader(shaderType);
    glShaderSource(shader, 1, &source, nullptr);
    glCompileShader(shader);

    // Check for compilation errors
    int success;
    char infoLog[512];
    glGetShaderiv(shader, GL_COMPILE_STATUS, &success);
    if (!success)
    {
        glGetShaderInfoLog(shader, 512, nullptr, infoLog);
        std::cerr << "Shader compilation error: " << infoLog << std::endl;
    }

    return shader;
}

// Function to create shader program
GLuint createShaderProgram(const char *vertexPath, const char *fragmentPath)
{
    GLuint vertexShader = compileShader(vertexPath, GL_VERTEX_SHADER);
    GLuint fragmentShader = compileShader(fragmentPath, GL_FRAGMENT_SHADER);

    GLuint program = glCreateProgram();
    glAttachShader(program, vertexShader);
    glAttachShader(program, fragmentShader);
    glLinkProgram(program);

    // Check for linking errors
    int success;
    char infoLog[512];
    glGetProgramiv(program, GL_LINK_STATUS, &success);
    if (!success)
    {
        glGetProgramInfoLog(program, 512, nullptr, infoLog);
        std::cerr << "Program linking error: " << infoLog << std::endl;
    }

    glDeleteShader(vertexShader);
    glDeleteShader(fragmentShader);

    return program;
}

// GLFW error callback
void glfw_error_callback(int error, const char* description)
{
    std::cerr << "GLFW Error " << error << ": " << description << std::endl;
}

int main()
{
    // Set error callback
    glfwSetErrorCallback(glfw_error_callback);
    
    // Initialize GLFW
    if (!glfwInit())
    {
        std::cerr << "Failed to initialize GLFW" << std::endl;
        return -1;
    }
    
    std::cout << "GLFW initialized successfully" << std::endl;

    // OpenGL version and profile
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);

    // Create window
    std::cout << "Creating GLFW window..." << std::endl;
    GLFWwindow *window = glfwCreateWindow(800, 600, "OpenGL Tutorial", nullptr, nullptr);
    if (!window)
    {
        std::cerr << "Failed to create GLFW window" << std::endl;
        glfwTerminate();
        return -1;
    }
    std::cout << "GLFW window created successfully" << std::endl;

    std::cout << "Making context current..." << std::endl;
    glfwMakeContextCurrent(window);
    glfwSwapInterval(1); // Enable vsync
    
    // Check for errors before GLEW
    GLenum err = glGetError();
    std::cout << "GL Error before glewInit: " << err << std::endl;

    // Initialize GLEW
    std::cout << "Initializing GLEW..." << std::endl;
    glewExperimental = GL_TRUE;
    
    // Try glewInit with error checking
    GLenum glewStatus = glewInit();
    std::cout << "glewStatus code: " << glewStatus << std::endl;
    
    // Always check for GL errors after glewInit
    err = glGetError();
    std::cout << "GL Error after glewInit: " << err << std::endl;
    
    if (glewStatus != GLEW_OK)
    {
        std::cerr << "GLEW Warning (code " << glewStatus << "): " << glewGetErrorString(glewStatus) << std::endl;
        std::cerr << "This is common on ARM systems, but GL is functional. Continuing..." << std::endl;
    }
    std::cout << "GLEW initialization completed" << std::endl;

    // Print system information
    std::cout << "OpenGL Version: " << glGetString(GL_VERSION) << std::endl;
    std::cout << "GLSL Version: " << glGetString(GL_SHADING_LANGUAGE_VERSION) << std::endl;
    std::cout << "Renderer: " << glGetString(GL_RENDERER) << std::endl;

    // Set viewport
    glViewport(0, 0, 800, 600);

    // Create shader program
    GLuint shaderProgram = createShaderProgram("shaders/vertex.glsl", "shaders/fragment.glsl");

    // Define triangle vertices
    float vertices[] = {
        // Positions         // Colors
        -0.5f, -0.5f, 0.0f, 1.0f, 0.0f, 0.0f, // Bottom-left
        0.5f, -0.5f, 0.0f, 0.0f, 1.0f, 0.0f,  // Bottom-right
        0.0f, 0.5f, 0.0f, 0.0f, 0.0f, 1.0f    // Top
    };

    // Create VAO and VBO
    GLuint VAO, VBO;
    glGenVertexArrays(1, &VAO);
    glGenBuffers(1, &VBO);

    glBindVertexArray(VAO);
    glBindBuffer(GL_ARRAY_BUFFER, VBO);
    glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

    // Position attribute
    glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 6 * sizeof(float), (void *)0);
    glEnableVertexAttribArray(0);

    // Color attribute
    glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 6 * sizeof(float), (void *)(3 * sizeof(float)));
    glEnableVertexAttribArray(1);

    glBindBuffer(GL_ARRAY_BUFFER, 0);
    glBindVertexArray(0);

    // Clear color
    glClearColor(0.1f, 0.1f, 0.1f, 1.0f);

    // Render loop
    while (!glfwWindowShouldClose(window))
    {
        // Input
        if (glfwGetKey(window, GLFW_KEY_ESCAPE) == GLFW_PRESS)
            glfwSetWindowShouldClose(window, true);

        // Clear screen
        glClear(GL_COLOR_BUFFER_BIT);

        // Use shader program
        glUseProgram(shaderProgram);

        // Draw triangle
        glBindVertexArray(VAO);
        glDrawArrays(GL_TRIANGLES, 0, 3);

        // Swap buffers and poll events
        glfwSwapBuffers(window);
        glfwPollEvents();
    }

    // Cleanup
    glDeleteVertexArrays(1, &VAO);
    glDeleteBuffers(1, &VBO);
    glDeleteProgram(shaderProgram);

    glfwTerminate();
    return 0;
}

