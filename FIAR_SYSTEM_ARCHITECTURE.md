# FIAR System Architecture Specification
## Deep Automation & Agentic Execution Blueprint
**System Names:** option_1 (`fiar-local-engine` | `fiar-cloud-graph`)

---

## 🛠️ Global System Prerequisite: Windows 11 Long Paths Activation

To prevent deep file paths in user profiles or cached OneDrive directories from throwing `FileNotFoundError` or `PathTooLongException`, the system includes an automated configuration utility. This script must be run once with administrative privileges before starting the local engine.

```python
import winreg
import ctypes
import sys

def enable_windows_long_paths():
    """Modifies Windows Registry to enable long paths support (>260 chars)."""
    registry_path = r"SYSTEM\CurrentControlSet\Control\FileSystem"
    try:
        if not ctypes.windll.shell32.IsUserAnAdmin():
            print("[-] Error: System modification requires Administrative privileges.")
            return False
            
        key = winreg.OpenKey(winreg.HKEY_LOCAL_MACHINE, registry_path, 0, winreg.KEY_SET_VALUE)
        winreg.SetValueEx(key, "LongPathsEnabled", 0, winreg.REG_DWORD, 1)
        winreg.CloseKey(key)
        print("[+] Success: Windows 11 Long Paths enabled (LongPathsEnabled = 1).")
        return True
    except Exception as e:
        print(f"[-] Critical: Failed to modify registry. Error: {str(e)}")
        return False

if __name__ == "__main__":
    enable_windows_long_paths()