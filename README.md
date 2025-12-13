# Task Management App (C++ / Dear ImGui)

A minimal desktop task management application built in C++ using Dear ImGui, GLFW, and OpenGL.
The app allows users to create, edit, delete, filter, and persist tasks with priority-based ordering.

This project focuses on clean UI, correct data handling, and fundamental C++ design, rather than heavy frameworks.

## Features

1. Add tasks with: Task name, Task description
2. Priority (Low / Medium / High)
3. Edit existing tasks
4. Delete tasks (with confirmation popup)
5. Filter tasks by priority
6. Automatic sorting: High → Medium → Low priority, FIFO ordering within each priority
7. Persistent storage (tasks are saved and restored)
8. Modern UI with: Rounded corners, Custom fonts, Priority indicators

## Getting Started

### Prerequisites -
1. g++ (C++17 or newer)
2. glfw
3. OpenGL development libraries
4. On Ubuntu/WSL -
```bash
sudo apt update
sudo apt install build-essential git libglfw3-dev libgl1-mesa-dev
```

To run the app locally or build upon it, follow these steps:

1. Clone the repository:
```bash
git clone https://github.com/AdeebKhan25/task_managment_app_CPP.git
```
2. Navigate to the project directory:
```bash
cd task_managment_app_CPP
```
3. Make the build script executable:
```bash
chmod +x build.sh
```
3. Build the app:
```bash
./build.sh
```
5. Run the app:
```bash
./task_management_app
```

## Tech Stack

1. Language: C++17
2. UI: Dear ImGui (Immediate Mode GUI)
3. Platform: Linux / WSL (Windows via WSL supported)

## Project Structure
```bash
task_managment_app_CPP/
├── main.cpp              # Application logic and UI
├── build.sh              # Build script
├── README.md             # Project documentation
├── tasks.txt             # Persistent task storage
├── imgui.ini             # ImGui layout state
├── fonts/                # Open-source fonts
│   ├── Poppins-Regular.ttf
│   ├── Poppins-Bold.ttf
│   ├── Roboto-Regular.ttf
│   ├── Roboto-Bold.ttf
│   └── Quicksand_Book.otf
└── third_party/
    └── imgui/             # Dear ImGui (vendored)
```

## Screenshots

1. Main Task View
   
![Main Task View](https://github.com/user-attachments/assets/e8cf40cd-797c-4bc0-95e6-18dbd303f228)

2. Add Task Popup
   
![Add Task Popup](https://github.com/user-attachments/assets/7cad213d-74ae-44f2-af67-01aeafe25bc1)

3. Edit Task Popup
   
![Edit Task Popup](https://github.com/user-attachments/assets/fc4af2e5-7ab7-4bd6-b06c-723bd4abb751)

4. Delete Task Popup
   
![Delete Confirmation](https://github.com/user-attachments/assets/48d1a889-ee1c-47e0-8739-979552535ed2)

## Known Limitations

1. Single-file architecture (main.cpp) — refactoring planned
2. No drag-and-drop reordering (by design)
3. No cloud sync (local-only persistence)

## Future Improvements

1. Codebase refactor (headers / source separation)
2. Keyboard shortcuts
3. Task deadlines
4. Search bar
5. Export / import tasks
   
## License

1. Project Code: MIT License
2. Dear ImGui: MIT License
3. Fonts: SIL Open Font License / Apache 2.0 (see respective font licenses)

### Further Assistance
If you need any more help or have other questions, feel free to ask. Happy coding! 🚀
