# Introduction to Linux

!!! abstract "Chapter Information"
    - **Module:** Linux Fundamentals
    - **Chapter:** 01
    - **Difficulty:** Beginner
    - **Prerequisites:** None
    - **Estimated Learning Time:** 2 Hours

## 1. Learning Objectives

After completing this chapter, students will be able to:

- Understand computer hardware and software.
- Explain the purpose of an operating system.
- Understand Linux and its history.
- Identify the major components of Linux.
- Differentiate between the kernel, shell and terminal.
- Understand Linux distributions.
- Explain the importance of Linux in DevOps.

---

## 2. What is a Computer?

A computer is an electronic device that accepts input,
processes information, stores data and produces output.

### Basic Working Principle

```mermaid
flowchart LR
    A[Input] --> B[Processing]
    B --> C[Output]
    B <--> D[Storage]
```

### Components of a Computer

| Component | Description | Example |
|---|---|---|
| CPU | Executes instructions | Intel, AMD, Apple Silicon |
| RAM | Temporary working memory | 8 GB, 16 GB |
| Storage | Persistent data storage | HDD, SSD |
| Input Device | Accepts user input | Keyboard, Mouse |
| Output Device | Displays results | Monitor, Printer |
| Network Interface | Enables communication | Ethernet, Wi-Fi |

---

## 3. Hardware and Software

### Hardware

Hardware refers to the physical components of a computer.

Examples:

- Processor
- Motherboard
- RAM
- Hard disk
- Keyboard
- Network card

### Software

Software is a collection of programs and instructions
that tells the computer what to do.

Examples:

- Operating systems
- Web browsers
- Database software
- Programming tools
- Mobile applications

---

## 4. What is an Operating System?

An operating system (OS) is system software that manages
computer hardware and provides services to applications.

It acts as an intermediary between applications and
computer hardware.

```mermaid
flowchart TD
    A[User] --> B[Applications]
    B --> C[Operating System]
    C --> D[Computer Hardware]
```

### Examples of Operating Systems

- Microsoft Windows
- Linux-based operating systems
- macOS
- Android
- iOS

### Functions of an Operating System

| Function | Responsibility |
|---|---|
| Process Management | Manages running programs |
| Memory Management | Allocates and manages RAM |
| File Management | Organizes files and directories |
| Device Management | Controls hardware devices |
| Security | Manages access and permissions |
| Networking | Enables network communication |
| User Management | Manages user accounts |

---

## 5. What is Linux?

Linux is a free and open-source, Unix-like kernel.

The Linux kernel, combined with system utilities,
libraries and applications, forms a complete
Linux-based operating system.

Linux is widely used in servers, cloud computing,
embedded systems, supercomputers and DevOps.

!!! tip "Important"
    Technically, Linux is the kernel.
    Ubuntu and Red Hat Enterprise Linux are
    complete Linux distributions.

---

## 6. History of Linux

| Year | Event |
|---|---|
| 1969 | Development of Unix began |
| 1983 | GNU Project was announced |
| 1991 | Linus Torvalds introduced Linux |
| 1992 | Linux adopted the GNU GPL license |
| 1993 | Debian project began |
| 2004 | Ubuntu was first released |
| 2013 | Docker was introduced |
| 2014 | Kubernetes was introduced |

Linux evolved through contributions from developers,
organizations and open-source communities worldwide.

---

## 7. What is Open-Source Software?

Open-source software provides access to its source code
under a license that permits inspection, modification
and redistribution.

### Benefits

- Transparency
- Community collaboration
- Customization
- Flexibility
- Reduced vendor dependency
- Opportunities for learning

### Examples

- Linux
- Git
- Kubernetes
- PostgreSQL
- Apache HTTP Server
- Python

!!! note
    Open source does not necessarily mean free of cost.
    Organizations may charge for support, services
    and subscriptions.

---

## 8. Linux Architecture

Linux-based systems contain several important layers.

```mermaid
flowchart TD
    A[Users]
    B[Applications and Utilities]
    C[System Libraries and Shells]
    D[System Call Interface]
    E[Linux Kernel]
    F[Hardware]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

### 8.1 Hardware

Physical resources such as CPU, RAM, storage
and network devices.

### 8.2 Kernel

The kernel is the core component of Linux.

Its responsibilities include:

- CPU scheduling
- Memory management
- Process management
- Device management
- File system management
- Network communication
- Access control

### 8.3 System Libraries

System libraries provide reusable functions that
applications can use to interact with the system.

Example: GNU C Library (glibc).

### 8.4 Shell

A shell is a program that interprets commands
and executes instructions.

Examples:

- Bash
- Zsh
- Fish
- Dash

### 8.5 Applications

Applications are programs that perform specific tasks.

Examples:

- Web servers
- Database servers
- Text editors
- Monitoring tools

---

## 9. Kernel, Shell and Terminal

| Component | Meaning |
|---|---|
| Kernel | Core of the operating system |
| Shell | Command interpreter |
| Terminal | Interface used to interact with a shell |
| Command | Instruction given to the system |

### How a Linux Command Works

```mermaid
flowchart TD
    A[User enters command]
    B[Terminal]
    C[Shell interprets command]
    D[Command or built-in executes]
    E[Kernel provides system services]
    F[Result displayed]

    A --> B --> C --> D
    D <--> E
    D --> F
```

### Example

```bash
ls
```

The shell interprets the command, and the command
lists the contents of the current directory.

---

## 10. CLI and GUI

### Command Line Interface (CLI)

A CLI allows users to interact with a computer
using text-based commands.

```bash
pwd
ls
whoami
```

### Graphical User Interface (GUI)

A GUI allows users to interact with a computer
using windows, icons, menus and buttons.

### Comparison

| Feature | CLI | GUI |
|---|---|---|
| Interaction | Text commands | Graphical controls |
| Automation | Easy to script | Often more difficult |
| Learning | Requires command knowledge | Usually intuitive |
| Resource Usage | Generally lower | Generally higher |
| Remote Management | Commonly used | Also possible |
| DevOps Usage | Extensive | Task dependent |

---

## 11. Linux Distributions

A Linux distribution is a complete operating system
built around the Linux kernel.

| Distribution | Common Usage |
|---|---|
| Ubuntu | Development, servers and cloud |
| Debian | Servers and stable environments |
| RHEL | Enterprise infrastructure |
| Rocky Linux | Enterprise Linux environments |
| AlmaLinux | Enterprise Linux environments |
| Fedora | Development and newer technologies |
| Kali Linux | Authorized security testing |
| Arch Linux | Customizable Linux environments |
| Linux Mint | Desktop computing |
| Amazon Linux | AWS workloads |

!!! success "Our Learning Environment"
    This course primarily uses Ubuntu and
    Red Hat Enterprise Linux for practical exercises.

---

## 12. Linux vs Windows vs macOS

| Feature | Linux Distributions | Windows | macOS |
|---|---|---|---|
| Kernel | Linux | Windows NT | XNU |
| Source Model | Mostly open source | Mostly proprietary | Mixed |
| Common Shell | Bash | PowerShell | Zsh |
| Customization | Generally high | Moderate | Moderate |
| Server Usage | Extensive | Extensive | Limited |
| Software Installation | Package managers | Installers and package managers | App Store and package managers |

---

## 13. Advantages of Linux

- Open-source ecosystem
- Powerful command-line tools
- Flexible configuration
- Strong automation capabilities
- Multiuser support
- Extensive server ecosystem
- Wide cloud platform support
- Large developer community

## 14. Limitations of Linux

- Initial command-line learning curve
- Some commercial applications may not be available
- Hardware compatibility can vary
- Administration requires technical knowledge
- Different distributions use different tools

---

## 15. Real-World Applications of Linux

| Industry | Application |
|---|---|
| Banking | Application and database servers |
| E-commerce | Web hosting and backend systems |
| Cloud Computing | Virtual machines and containers |
| Telecommunications | Network infrastructure |
| Artificial Intelligence | Model training and deployment |
| Cybersecurity | Monitoring and authorized testing |
| Manufacturing | Industrial and embedded systems |
| Education | Research and programming |

---

## 16. Linux in Cloud Computing

Linux is widely used across major cloud platforms.

Examples:

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)

```mermaid
flowchart TD
    A[Cloud Platform]
    A --> B[Linux Virtual Machine]
    B --> C[Web Server]
    B --> D[Database]
    B --> E[Application]
    B --> F[Monitoring Agent]
```

---

## 17. Why Linux is Important in DevOps

DevOps engineers use Linux for:

- Server administration
- Application deployment
- Shell scripting
- Infrastructure automation
- Container management
- CI/CD pipelines
- Log analysis
- System monitoring
- Security and patch management
- Production troubleshooting

### DevOps Technology Ecosystem

```mermaid
flowchart TD
    A[Linux Fundamentals]
    A --> B[Networking]
    A --> C[Shell Scripting]
    B --> D[Cloud Computing]
    C --> E[Automation]
    D --> F[Docker]
    E --> F
    F --> G[Kubernetes]
    G --> H[CI/CD]
    H --> I[Production Operations]
```

---

## 18. Career Opportunities

Linux knowledge is valuable for the following roles:

| Role | Primary Responsibility |
|---|---|
| Linux Administrator | Manage Linux servers |
| DevOps Engineer | Automate software delivery |
| Cloud Engineer | Manage cloud infrastructure |
| SRE | Improve system reliability |
| Platform Engineer | Build internal platforms |
| Security Engineer | Protect infrastructure |
| Database Administrator | Manage database systems |

---

## 19. Chapter Summary

- An operating system manages computer resources.
- Linux is an open-source, Unix-like kernel.
- A distribution provides a complete operating environment.
- The kernel manages hardware and system resources.
- A shell interprets commands.
- A terminal provides an interface to the shell.
- Linux is an important foundation for DevOps.

---

## 20. References and Further Learning

- [Linux Kernel Documentation](https://docs.kernel.org/)
- [GNU Project](https://www.gnu.org/)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)
- [Red Hat Documentation](https://docs.redhat.com/)
- [Linux Foundation](https://www.linuxfoundation.org/)

---

!!! success "Next Step"
    Continue to [Linux Commands](commands.md)
    and begin your hands-on learning journey.
mkdocs serve