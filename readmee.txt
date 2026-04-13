import subprocess
import platform
import datetime
import psutil  # Requires: pip install psutil

def get_system_info():
    system = platform.system()
    report = f"=== SYSTEM INFO REPORT ===\n"
    report += f"Generated: {datetime.datetime.now()}\n"
    report += f"OS: {system}\n\n"

    # 1. CPU Usage
    cpu_percent = psutil.cpu_percent(interval=1)
    report += f"CPU Usage: {cpu_percent}%\n"

    # 2. Memory Usage
    memory = psutil.virtual_memory()
    report += f"Memory Usage: {memory.percent}% (Total: {memory.total // 1024**3} GB, Used: {memory.used // 1024**3} GB)\n"

    # 3. Disk Usage
    disk = psutil.disk_usage('/')
    report += f"Disk Usage: {disk.percent}% (Total: {disk.total // 1024**3} GB, Used: {disk.used // 1024**3} GB)\n"

    # 4. Network Interfaces (IP Info)
    if system == "Windows":
        commands = [
            ("IP Config", "ipconfig /all"),
            ("System Info", "systeminfo"),
            ("Disk Space", "wmic logicaldisk get size,freespace,caption"),
        ]
    else:
        commands = [
            ("IP Info", "ifconfig"),
            ("Disk Space", "df -h"),
            ("System Info", "uname -a"),
        ]

    for name, cmd in commands:
        report += f"--- {name} ---\n"
        try:
            result = subprocess.run(cmd, shell=True, capture_output=True, text=True, check=True)
            report += result.stdout + "\n"
        except Exception as e:
            report += f"Error running {cmd}: {e}\n\n"

    # 5. List Running Processes (Top 10)
    report += "--- Running Processes (Top 10) ---\n"
    try:
        for proc in psutil.process_iter(['pid', 'name', 'cpu_percent', 'memory_percent']):
            report += f"PID: {proc.info['pid']}, Name: {proc.info['name']}, CPU: {proc.info['cpu_percent']:.1f}%, Memory: {proc.info['memory_percent']:.1f}%\n"
    except Exception as e:
        report += f"Error fetching processes: {e}\n"

    return report

# Save to file
report = get_system_info()
filename = f"system_report_{datetime.datetime.now().strftime('%Y%m%d_%H%M%S')}.txt"
with open(filename, "w") as f:
    f.write(report)

print(f"✅ Report saved to {filename}")