#Welcome to the sysinfo-cli wiki!
1️⃣ Home Page
## sysinfo-cli

Welcome to **sysinfo-cli** — a simple shell script to display your system information in a clean and colorful format.  

This project is designed to help beginners and developers:
- Learn shell scripting
- Understand GitHub workflows
- Experience CI/CD with GitHub Actions

Use this project to explore shell scripting and improve your terminal productivity.

2️⃣ Installation
## Installation

1. Clone the repository:
```bash
git clone https://github.com/<username>/sysinfo-cli.git
cd sysinfo-cli


Make the script executable:

chmod +x sysinfo.sh


Run the script:

./sysinfo.sh


Run tests (optional):

chmod +x tests/test_sysinfo.sh
./tests/test_sysinfo.sh


Color output is already enabled for better readability.


---

### **3️⃣ Features (Working)**

```markdown
## Features (Working)

These are the features currently available in `sysinfo-cli`:

### System Information
- Hostname
- Operating System
- Kernel version
- Uptime
- Current User

### CPU Information
- CPU model name

### Memory Usage
- Total and used memory

### Disk Usage
- Total disk usage

### Network Info
- IPv4 addresses

### Extras
- Color-coded output for readability
- Simple CI/CD workflow via GitHub Actions
- Automated test script: `tests/test_sysinfo.sh`

4️⃣ Roadmap / Upcoming Updates
## Roadmap / Upcoming Updates

We are planning to add these features soon:

### New Features
- Add argument for **short/long mode**
- Add **version flag**: `sysinfo.sh --version`
- Add **backup script**: Save system info to a file
- Add **logging**: Save outputs with timestamp

### Improvements
- Enhance color scheme
- Optimize memory and CPU display
- Add **interactive menu** for selecting sections
- Add **network speed test**
- Add **Windows compatibility**

### Tasks Board
- See [Projects Tab](https://github.com/<username>/sysinfo-cli/projects) for task tracking

5️⃣ Contributing
## Contributing

We welcome contributions! Here's how to contribute:

1. Fork the repository
2. Create a new branch:
```bash
git checkout -b feature/your-feature-name


Make your changes (scripts, tests, docs)

Commit your changes:

git add .
git commit -m "Add your feature description"


Push to your fork:

git push origin feature/your-feature-name


Open a Pull Request to the main repository

Wait for review and CI/CD checks to pass


---

### **6️⃣ FAQ**

```markdown
## FAQ

**Q: What if the colors don’t show?**  
A: Make sure your terminal supports ANSI colors. On most Linux and macOS terminals, colors work by default.

**Q: Can I run this on Windows?**  
A: Only on WSL (Windows Subsystem for Linux) or Git Bash. Full native Windows support is coming.

**Q: How do I run tests?**  
A: Execute:
```bash
chmod +x tests/test_sysinfo.sh
./tests/test_sysinfo.