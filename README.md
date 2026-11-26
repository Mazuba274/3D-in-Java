# 3D Graphics Rendering in Java

## Project Overview

**3D Graphics Rendering in Java** is a desktop application developed using Java Swing. The project demonstrates fundamental 3D computer graphics concepts, including geometric modelling, triangle subdivision, matrix transformations, object rotation, depth buffering and colour shading.

The application renders a coloured 3D geometric object and allows users to interactively rotate it using horizontal and vertical sliders.

## Objectives

The main objectives of this project are to:

- Explore 3D graphics programming using Java.
- Implement geometric modelling using vertices and triangles.
- Apply matrix transformations to rotate 3D objects.
- Implement triangle subdivision to refine a geometric surface.
- Apply Z-buffering for depth management during rendering.
- Implement basic colour shading to improve visual appearance.
- Develop an interactive desktop interface using Java Swing.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Java Swing | Desktop graphical user interface |
| Java AWT | Graphics rendering and drawing |
| Graphics2D | 2D drawing operations |
| BufferedImage | Rendering image buffer |
| IntelliJ IDEA | Development environment |
| Git & GitHub | Version control and project hosting |

## Features and Functionality

### 1. 3D Object Rendering
The application creates a 3D geometric object using vertices and triangular faces.

### 2. Triangle Subdivision
The application subdivides triangular faces into smaller triangles to produce a more refined geometric surface.

### 3. Interactive Object Rotation
Two sliders allow users to manipulate the rendered object:

- Horizontal rotation (Heading): -180° to 180°.
- Vertical rotation (Pitch): -90° to 90°.

### 4. Matrix Transformations
A custom 3×3 matrix implementation performs transformations on 3D vertices.

### 5. Z-Buffering
A depth buffer determines which surfaces are visible when different triangles overlap.

### 6. Colour Shading
The application applies shading based on surface orientation, using the original colours assigned to the triangular faces.

## Project Structure

```text
3D-in-Java/
│
├── src/
│   └── Main.java
│
├── .gitignore
├── README.md
└── 3D in java.iml
```

The `Main.java` file contains the main application, rendering logic, and supporting classes (`Vertex`, `Triangle`, and `Matrix3`).

## Installation and Execution

### Prerequisites

- Java Development Kit (JDK 8 or later).
- IntelliJ IDEA.
- A Windows, Linux or macOS computer with a graphical desktop environment.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Mazuba274/3D-in-Java.git
```

### Step 2: Open the Project

1. Launch IntelliJ IDEA.
2. Select **Open**.
3. Navigate to the cloned project directory.
4. Open the project.

### Step 3: Configure the JDK

1. Open File → Project Structure.
2. Select Project.
3. Choose an installed JDK.
4. Apply the changes.

### Step 4: Run the Application

1. Open `src/Main.java`.
2. Locate the `main()` method.
3. Click the green Run icon beside the method.
4. The application window should appear.

## Screenshots

Screenshots demonstrating the application's interface and functionality will be added here.

### Main Application Interface

![Main Application Screenshot](screenshots/main-interface.png)

### Horizontal Rotation

![Horizontal Rotation Screenshot](screenshots/horizontal-rotation.png)

### Vertical Rotation

![Vertical Rotation Screenshot](screenshots/vertical-rotation.png)

## Learning Outcomes

Through this project, I explored:

- Fundamental 3D graphics concepts.
- Object-oriented programming in Java.
- Geometric modelling using vertices and triangles.
- Matrix multiplication and coordinate transformations.
- Basic software-based graphics rendering.
- Graphical user interface development with Java Swing.

## Future Improvements

Potential enhancements include:

- Adding more 3D geometric objects.
- Implementing zoom and scaling controls.
- Improving the rendering and lighting algorithms.
- Adding mouse-based object manipulation.
- Introducing additional shading techniques.
- Improving the graphical user interface.

## Author

**Mazuba Hamuchenje**

Computer Science Graduate | Java Developer

GitHub: [Mazuba274](https://github.com/Mazuba274)

---

*This project was developed as a practical exploration of 3D computer graphics and Java programming.*
