---
title: "Computer Software and Operating System"
chapter: 3
---

# Chapter 3 : Computer Software and Operating System

## Software

- Software is a set of programs written to perform a particular task on a computer.
- Software acts as an interface between the computer and the user.
- It tells the computer what to do and how to do it.
- Computer hardware is useless without software.

### Categories of Software

```text
Software
├── System software
│   ├── Operating system
│   ├── Language processors/translators
│   ├── Utility software
│   └── Device drivers
└── Application software
    ├── Web-based software
    └── Mobile applications
```

### 1. System Software

- System software is a set of programs that makes the computer work and supports the execution of user programs.
- Controls and coordinates computer hardware and software.
- Manages resources, memory, files and task scheduling.
- Performs language translation, software repairing and system maintenance.

#### a. Operating System (OS)

- A set of system programs that controls the execution of application programs.
- Acts as an interface between the user and computer hardware.
- Manages CPU, memory, input/output devices, files, security and virtual storage.
- Examples: Windows, MS-DOS, macOS, Linux, UNIX, FreeBSD, Android, iOS and Chrome OS.

#### b. Language Processors / Translators

- System software that converts instructions written in one language into another language.
- Translates high-level or assembly language into machine language.
- Three types: Assembler, Compiler and Interpreter.

#### c. Utility Software

- Software designed to manage, maintain and tune computer hardware and software.
- Also known as service programs or utility routines.
- Examples: antivirus, backup utility, disk checker, data compression, disk compression, disk cleaner, disk defragmenter, disk partitioner, file manager, network manager and screen saver.

#### d. Device Driver

- Specialized software that enables hardware devices to work with the operating system.
- Instructs hardware devices how to function.
- Examples: printer driver, scanner driver and Windows drivers.

### 2. Application Software

- User-oriented software developed to solve particular user problems.
- Makes the user's tasks easier.
- Performs specific tasks such as creating documents, playing games, listening to music, browsing the web, preparing bills and mark-sheets.

#### a. Tailored Software (Custom Software)

- Developed according to the needs of a particular user or organization.
- Designed to solve specific problems for specific users.
- Examples: hotel reservation software and e-payment software.

#### b. Packaged Software

- Generalized software developed for general-purpose use.
- Provides standard tools and technologies for specific kinds of work.
- Examples: word processing, database, graphics, animation and web designing software.

**Advantages of Packaged Software**
- Saves time, expense and programming effort.
- Generally reliable and well tested.
- Relatively fast and easy to access.
- Usually user-friendly.

**Disadvantages of Packaged Software**
- May not exactly meet the needs of a particular user.
- Keeping track of new versions and purchasing upgrades may be difficult and expensive.

#### Difference between Application Software and System Software

| Application Software | System Software |
|---|---|
| Solves particular user problems. | Operates and manages hardware and system resources. |
| User-oriented. | Hardware-oriented. |
| Requires system software to operate. | Supports the operation of application software. |
| Computer can run without application software. | Computer cannot normally operate without system software. |
| Comparatively easier to develop. | More difficult to develop. |
| Examples: MS Office, Tally, banking software. | Examples: Windows, Android, device drivers, compilers, antivirus. |

---

## Operating System

- An operating system is system software that manages computer hardware and software resources and provides common services for computer programs.
- An operating system is an interface between the user of a computer and the computer hardware.
- An operating system is a resource manager that allocates and de-allocates resources such as the processor, main memory, storage, and input and output devices among different programs.

```
+--------------------------------------+
|       Shell / User Interface         |
|  +--------------------------------+  |
|  |       System Utilities         |  |
|  |  +--------------------------+  |  |
|  |  |         Kernel           |  |  |
|  |  |  +--------------------+  |  |  |
|  |  |  |     Hardware       |  |  |  |
|  |  |  +--------------------+  |  |  |
|  |  +--------------------------+  |  |
|  +--------------------------------+  |
+--------------------------------------+
```
*Figure: Layered structure of an operating system*

**Shell:** the command interpreter that takes user commands and passes them to the kernel.

**Kernel:** the core of the OS that stays in memory and controls the hardware directly (manages processes, memory, files and devices).

**Utilities:** application and helper programs used by users.

---

## Functions of an Operating System

An operating system performs many functions to manage the computer. The most important ones are described below.

#### (a) Process Management

- A process is a program in execution.
- The OS creates and deletes processes as well as suspends and resumes them
- It also schedules processes so that the processor is shared fairly and efficiently among them.

#### (b) Memory Management

- Main memory is a large collection of storage locations, each with its own address.
- The OS keeps track of which parts of memory are in use and by which process, decides which processes to load when space becomes free, and allocates and releases memory as needed.

#### (c) File Management

- A file is a named collection of related information.
- The OS creates and deletes files and folders, stores them on disk.
- It provides tools to open, read, write, and organize them.

#### (d) Device or Input and Output Management

- The operating system controls all the devices attached to the computer using small programs called device drivers.

#### (e) Secondary Storage Management

- Because main memory is small and loses its contents when power is off, computers use secondary storage such as hard disks and solid state drives.
- The operating system manages free space, allocates storage to files, and schedules disk requests for good performance.

#### (f) Security and Protection

- The operating system protects the system and its data using passwords, user accounts, and access control.
- Protection means controlling how processes and users are allowed to reach the resources of the computer.

#### (g) User Interface

- The operating system provides a way for the user to communicate with the computer.
- This may be a command line interface, where the user types text commands, or a graphical user interface, where the user works with windows, icons, menus, and a pointer.

#### (h) Deadlock Prevention

- Deadlock occurs when processes wait indefinitely for resources held by each other.
- OS Prevents processes from entering a deadlock situation.
- It controls the allocation of resources among processes.

#### (i) Virtual Storage (Virtual Memory)

- It uses secondary storage as an extension of main memory (RAM).
- It allows programs larger than physical memory to execute.
- Transfers required pages between RAM and secondary storage.

---

## Types of Operating System by processing

#### (a) Batch Operating System

- In a batch system, similar jobs are collected into a group called a batch and processed one after another without any interaction from the user.
- It is suited to large, repetitive tasks that do not need user attention.
- **Examples:** IBM OS/360

#### (b) Multiprogramming Operating System

- It keeps several jobs in memory at the same time.
- When one job pauses for input or output, the processor switches to another job that is ready.
- **Examples:** IBM OS/360 in multiprogramming mode

#### (c) Time-Sharing or Multitasking Operating System

- A time-sharing system lets many users share one computer at the same time.
- Each user or task is given a small slice of processor time called a time quantum.
- It gives quick response and good interaction.
- **Examples:** UNIX, Linux, and Multics.

#### (d) Multiprocessing Operating System

- A multiprocessing system uses two or more processors in one computer.
- The processors share memory and devices and run instructions in parallel.
- The system is more reliable, since work can continue if one processor fails.
- **Examples:** modern Windows, Linux, and macOS running on multi core processors

#### (e) Real-Time Operating System

- A real-time operating system is used where results must be produced within strict time limits.
- It is highly reliable and responds very quickly.
- It is used to control machines and processes that cannot wait.
- **Examples:** RTLinux, QNX, and the systems used in air traffic control, car airbags, and medical monitors.

#### (f) Distributed Operating System

- A distributed operating system manages a group of separate computers connected by a network and makes them appear to the user as one system.
- Resources such as files and printers are shared across machines.
- It gives better performance, resource sharing, and reliability.
- **Examples:** Amoeba, Plan 9, etc.

#### (g) Network Operating System

- A network operating system runs on a server and offers services such as file sharing, printer sharing, and user management to client computers on a network.
- It offers security and central control over network resources.
- **Examples:** Microsoft Windows Server, Novell NetWare, etc.

---

## Classification of OS based on User Interface

### (a) Command Line Interface(CLI) or Character User Interface(CUI)

- It is an interface where all the commands are written and executed within a line that are written in the character pattern.
- This interface don't support graphics as well as pictures.
- DOS (Disk Operating System) is an example of it.

#### Features of CUI

- CUI is less user-friendly than GUI.
- Commands are used to instruct the computer.
- User needs to remember the commands for operating this system.
- It cannot display graphics, icons, pictures, multimedia etc.
- Pointing devices like mouse, joystick, trackball, track pad are not recognized
- CUI based OS are usually 8 bit or 16 bit OS.
- It is much faster than GUI based operating system
- It is single task and single user OS.
- It can be used in low memory and low processing speed.

### (b) Graphical User Interface (GUI)

- In such type of interface user need not to write any command for any functions.
- The execution of any of the program or the command is done just by a click of a mouse on the icon of the related tasks.
- Windows is an example of it.

#### Features of GUI

- GUI interface is easy to operate and user friendly
- Peripherals like mouse, joystick, light pen etc. can be used.
- Image, games can be played in easy way.
- User doesn't need to remember all the command.
- GUI environment is full of multimedia operating and animation
- It requires large memory space and faster processors to operate.
- It is capable of operating multitasking, multiprogramming, and multi-user system.
- GUI based OS are usually 32 and 64 bits.

---

## Windows Operating System

- Microsoft Windows is a GUI (Graphical User Interface) based operating system developed by Microsoft Corporation.
- Used in home and business desktops, laptops, notebooks and media centers.
- Provides GUI, desktop, virtual memory management, Control Panel, multitasking and peripheral device support.

**Features of Windows**
- Advanced OS developed after DOS.
- GUI-based and user-friendly.
- Uses graphics, colors, icons, folders, desktop and multimedia.
- Supports multitasking, multi-user and multiprogramming environments.

**Basic Components of GUI**
- **Pointer:** On-screen symbol used to select objects and commands; controlled by pointing devices.
- **Icons:** Small pictures representing commands, files or windows.
- **Desktop:** Display area where icons are grouped.
- **Windows:** Separate screen areas used to run programs or display information; can be moved and resized.
- **Menus:** Lists of choices used to execute commands.
- **Folders:** Graphical representations of directories.

### UNIX

- Powerful, flexible and manageable OS with good utilities and communication abilities.
- Supports multi-user, multitasking and multiprocessing environments.
- Originally used on larger computers such as mainframes and minicomputers.
- Developed by AT&T Bell Labs around 1970.
- Developed using C and assembly language.

### Linux

- Powerful, open-source, UNIX-based operating system
- Developed by Linus Torvalds at the University of Helsinki, Finland, as a college project.
- Supports multi-user, multitasking, multiprogramming and multiprocessing environments.
- Runs on various processor platforms and is popular for servers.
- Examples of distributions: Red Hat, Ubuntu, Debian, etc.

---

## Mobile Operating System

- An OS specifically designed for mobile devices such as smartphones, PDAs, tablets, wearables and other handheld devices.
- Manages mobile hardware and enables applications to run in a user-friendly way.

### Types of Mobile Operating System

### 1. Android

- Partly open-source, Linux-based mobile OS developed by Google and launched in 2008, as described in the source.
- Provides security, memory management, process management, networking and device driver services.

### 2. Apple iOS

- Proprietary mobile OS developed by Apple in 2007.
- Used in Apple products such as iPhone, iPod and iPad, as described in the source.

### 3. Windows Phone OS

- Proprietary mobile OS developed by Microsoft Corporation.
- Used in smart devices such as smartphones and touch devices.

### 4. Symbian OS

- Open-source mobile OS written in C++.
- Mostly used in Nokia phones.

### 5. BlackBerry Secure

- Operating system developed by BlackBerry.
- Based on the Android Open Source Project

### 6. ColorOS

- Customized OS based on the Android Open Source Project (AOSP).
- Developed by OPPO Electronics Corp.
- Associated with OPPO and Realme devices.

### 7. EMUI

- Stands for Emotion User Interface.
- Developed by Huawei Technologies Co. Ltd.
