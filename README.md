# Hi, I'm Daniel Sefu

I'm a Computer Engineering graduate (Algonquin College, December 2026) based in Ottawa. I work from the hardware up: real-time C on QNX Neutrino, firmware for AVR microcontrollers (ATmega328P and ATmega2560), and the web and backend software that sits on top. I speak English and French.

I'm looking for entry-level roles in **embedded systems, firmware, IoT, hardware validation, or software engineering**.

danielsefu10@gmail.com · [LinkedIn](https://www.linkedin.com/in/daniel-sefu-a95182256)

---

## Embedded & Real-Time Projects

### [QNX Metronome Resource Manager](https://github.com/dans1285/qnx-metronome-resource-manager)
A multi-threaded device driver-style resource manager in C for QNX Neutrino, controlled through `/dev/local/metronome`. One POSIX timer delivers pulses to a dedicated timing thread, so tempo changes and pauses take effect live without the beat drifting.
- **Design:** separated I/O from timing, used one re-armed timer instead of sleep loops, and shut down in a fixed, safe order.
- **Problem solved:** a startup deadlock where `name_open()` waited for a reply from a thread that hadn't been created yet.
- [Design notes](https://github.com/dans1285/qnx-metronome-resource-manager/blob/main/DESIGN.md) · [One-page report](https://github.com/dans1285/qnx-metronome-resource-manager/blob/main/docs/REPORT.pdf)

### [QNX Door Entry System](https://github.com/dans1285/qnx-door-entry-system)
A three-process airlock controller in C for QNX Neutrino, using synchronous message passing (`MsgSend` / `MsgReceive` / `MsgReply`).
- **Design:** a data-driven, function-pointer state machine with 9 states instead of about 16, input that is ignored by default unless it's the expected next step, and output kept in order by delaying replies instead of using locks.
- [Design notes](https://github.com/dans1285/qnx-door-entry-system/blob/main/DESIGN.md) · [One-page report](https://github.com/dans1285/qnx-door-entry-system/blob/main/docs/REPORT.pdf)

### [Embedded Systems & IoT Telemetry Suite](https://github.com/dans1285/embedded-systems-portfolio)
Firmware in C/C++ for AVR microcontrollers (ATmega328P and ATmega2560): interrupt-driven inputs, non-blocking timers, multiplexed 7-segment displays, and multi-board sensor networks that stream DHT11, ultrasonic, and PIR readings to a Node-RED dashboard.

### WaveGen Technologies Inc. – Capstone (Physics Lead)
I built the Python physics engine for WaveGen's patented Dynamic Adaptive Mooring System (DAMS). It models wave motion, buoy heave, and absorbed power, and serves the results through a Flask REST API in Docker. *The code belongs to the client and isn't public.*

## Web & Software Projects

### [Event Signup Manager](https://github.com/dans1285/event-signup-manager)
An ASP.NET Core MVC app (C#, EF Core, SQL Server) for managing events and attendees, with banner uploads to Azure Blob Storage.
- **Design:** storage behind an interface with a local fallback (dependency inversion), protection against over-posting, anti-forgery tokens on every form, and a unique index that blocks duplicate signups.
- **Testing:** 25 end-to-end HTTP checks.
- [Design notes](https://github.com/dans1285/event-signup-manager/blob/main/DESIGN.md)

### [Bytown Bistro Website](https://github.com/dans1285/bytown-bistro-php)
A PHP and MySQL restaurant site with a newsletter signup and a secure admin area.
- **Design:** PDO prepared statements, output escaping against XSS, bcrypt password hashes, an admin-only mailing list, and configuration through environment variables.
- [Design notes](https://github.com/dans1285/bytown-bistro-php/blob/main/DESIGN.md)

### [Java Projects](https://github.com/dans1285/Java)
Java projects using data structures and object-oriented design, including a postal code validation system built with regular expressions, custom exceptions, and file I/O.

---

## Skills

- **Embedded & Real-Time:** C, C++, QNX Neutrino RTOS, POSIX threads and timers, message passing, resource managers, ISRs, AVR (ATmega328P / ATmega2560), UART, I2C
- **Software:** C#, ASP.NET Core, Entity Framework Core, Java, Python, Flask, PHP, JavaScript, SQL (SQL Server, MySQL)
- **Tools:** Git, Docker, Azure, Linux, QNX Momentics, VMware, Visual Studio, Node-RED, oscilloscopes, logic analyzers
