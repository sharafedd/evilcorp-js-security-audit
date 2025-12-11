# evilcorp_js Security Analysis: Fuzzing, Vulnerability Discovery & Patch Development

This project presents a complete software-security evaluation of **evilcorp_js**, a lightweight JavaScript-like interpreter, performed as part of a university coursework. The work includes:
- AFL++ fuzzing  
- Crash triage and vulnerability analysis  
- Patch development and validation  
- CVE report creation  
- Automated Docker-based testing environments  


## Repository Structure

```
.
├── evilcorp_js_security_analysis.pdf   # Technical report
├── CVE-2025-00014.txt                  # CVE report
│
├── fuzz/                         # AFL++ fuzzing environment
│   ├── Dockerfile
│   ├── run.sh
│   ├── js.c                      # Fuzzing target
│   └── in/seed                   # Custom seed file
│
└── fixed/                      
    ├── Dockerfile                # Builds environment
    ├── run.sh
    ├── js.c
    ├── js.patch                  # Patch fixing the bug
    └── crash_input               # One AFL++ crash for analysis
```


## Running AFL++ Fuzzing

```bash
cd fuzz
chmod +x run.sh
./run.sh
```

## Testing the Patched Build
```bash
cd fixed
chmod +x run.sh
./run.sh
```

