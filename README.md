# Memory-Forensics-BlackEnergy-Rootkit

A self-paced DFIR lab using Volatility to analyze a Windows memory image and detect rootkit activity (BlackEnergy2).

---

## 1. Architecture of the Lab

- Ubuntu — Analysis Machine  
- Windows XP Memory Image — Victim  
- Volatility — Memory Forensics Tool  

---

## 2. Lab Scenario

The objective was to analyze a compromised Windows system where BlackEnergy2 rootkit infected Shadowbrooks digital infrastructure.

The goal was to:
1. Perform memory analysis on the image  
2. Identify hidden or injected malicious processes  
3. Locate and extract the rootkit payload  
4. Detect kernel-level manipulations (SSDT hooks)  

---

## 3. Investigation Process

The memory image was analyzed using various Volatility plugins to pivot from user-mode anomalies to kernel-mode persistence.

### Step A: Tool Reconnaissance

Explored Volatility plugins and confirmed environment setup.

```bash
python volatility/vol.py -h
```
Step B: Process Enumeration

Listed all running processes to establish baseline activity.

```bash
python volatility/vol.py -f BlackEnergy.vmem --profile=WinXPSP2x86 pslist --output=text --output-file=Outputs/image_ps.txt
```
Step C: Malware Detection (malfind)

Used malfind to identify injected code regions.

```bash
python volatility/vol.py -f BlackEnergy.vmem --profile=WinXPSP2x86 malfind
```
Observation:

- Target: svchost.exe
- Indicator: PAGE_EXECUTE_READWRITE
- Presence of MZ header

Step D: Memory Dumping

Extracted suspicious memory regions.

```bash
python volatility/vol.py -f BlackEnergy.vmem --profile=WinXPSP2x86 malfind -D Outputs/
```
Step E: String Analysis & Payload Identification

Ran strings on dumped memory.
```bash
strings dump.0x30000.dmp
```
output
```bash
C:\Windows\System32\drivers\str.sys
```
Step F: Kernel Hook Detection (SSDT)

Analyzed SSDT for potential rootkit hooks.

```bash
python volatility/vol.py -f BlackEnergy.vmem --profile=WinXPSP2x86 ssdt --output=text --output-file=Outputs/ssdt_shots.txt
```
Filtered legitimate entries:

```bash
cat Outputs/ssdt_shots.txt | egrep -v '(ntoskrnl|win32k)
```
Observation:

- 14 suspicious SSDT entries
- Not linked to legitimate kernel modules

Step G: Module Mapping

Mapped suspicious addresses to kernel modules.
```bash
python volatility/vol.py -f BlackEnergy.vmem --profile=WinXPSP2x86 modules > Outputs/modules.txt
```
```bash
cat Outputs/modules.txt | grep <suspicious_address>
```

Step H: Artifact Integrity

Generated SHA256 hash of dumped file.
```bash
sha256sum Outputs/<dump_file>.dmp
```

4. Findings
- Injected process: svchost.exe
- Injection indicators: PAGE_EXECUTE_READWRITE, MZ header
- Malicious driver: C:\Windows\System32\drivers\str.sys
- Persistence: SSDT hooking
- Suspicious hooks: ~14
- Malicious module identified
- SHA256 hash generated

5. Key Learnings
- Memory forensics reveals hidden malware artifacts
- Rootkits manipulate kernel structures like SSDT
- Volatility plugins are essential for DFIR
- Injection detection relies on memory permissions + headers

6. Notes
- Performed in a controlled lab environment
- Focus on investigation methodology
- No screenshots included
