# Calculator Using Swing

A simple desktop calculator implemented in Java using the Swing GUI toolkit. This project demonstrates a small graphical calculator application that performs basic arithmetic operations and provides a minimal, easy-to-follow Swing-based UI.

## Features

- Basic arithmetic: addition, subtraction, multiplication, division
- Clear / reset functionality
- Graphical user interface built with Java Swing
- Small, easy-to-read codebase suitable for learning Swing basics

## Requirements

- Java Development Kit (JDK) 8 or newer
- An IDE such as IntelliJ IDEA, Eclipse, or NetBeans (recommended) or a working command-line Java toolchain

## Running the application

Option 1 — Run from an IDE

1. Open the project in your preferred Java IDE.
2. Locate the class with the `main` method (commonly named `Calculator`, `Main`, or similar) and run it.

Option 2 — Compile and run from the command line

1. From the repository root, compile the source files (adjust paths to match your project layout):

   Unix/macOS:
   ```bash
   mkdir -p out
   find src -name "*.java" > sources.txt
   javac -d out @sources.txt
   ```

   Windows (PowerShell):
   ```powershell
   New-Item -ItemType Directory -Force -Path out
   Get-ChildItem -Recurse -Filter *.java -Name | Out-File sources.txt
   javac -d out @sources.txt
   ```

2. Run the application, replacing `com.example.Main` with the fully qualified name of the main class in this repo:

   ```bash
   java -cp out com.example.Main
   ```

If your project uses Maven or Gradle, build and run with the usual commands:
- Maven: `mvn clean package` then `java -jar target/your-app.jar`
- Gradle: `gradle build` then `java -jar build/libs/your-app.jar`

## Project structure (example)

- src/ - Java source files
- resources/ - UI resources (if any)
- README.md - this file

Adjust paths and commands to match this repository's actual structure.

## Contributing

Contributions, issues and feature requests are welcome. To contribute:

1. Fork the repository.
2. Create a branch for your change: `git checkout -b feature/my-feature`
3. Make your changes and commit them with a clear message.
4. Push your branch and open a pull request.

When opening an issue or PR, include:
- A clear description of the problem or feature
- Steps to reproduce (if applicable)
- Java version and operating system

## Possible improvements

- Add keyboard input support
- Add decimal/percentage and more advanced operations
- Implement input history or memory functions
- Improve layout and styling of the UI

## License

This project is provided under the MIT License — see the LICENSE file for details. Replace with another license if preferred.

## Contact

If you have questions or need help, open an issue on the repository or reach out to the repository owner.
