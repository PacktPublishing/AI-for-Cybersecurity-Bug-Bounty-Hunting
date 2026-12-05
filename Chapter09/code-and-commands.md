# Chapter 9: Shell Globbing and Command Interpretation: code and commands

All commands from this chapter, in the order they appear. Copied from the chapter as written. Run only in your own lab or on systems you are authorised to test.

## Establishing shell globbing foundations

### Practicing filename expansion with wildcard, bracket, range, and exclusion patterns

```bash
bash$ ls -l
```

```bash
bash$ ls -l t?.sh
```

```bash
bash$ ls -l [ab]*
```

```bash
bash$ ls -l [a-c]*
```

```bash
bash$ ls -l [^ab]*
```

```bash
bash$ ls -l {b*,c*,*est*}
```

### Checking matched files with Bash tests and loops across Linux-like systems

```bash
bash$ echo *
```

```text
a.1 b.1 c.1 t2.sh test1.txt
```

```bash
bash$ echo t*
```

```text
t2.sh test1.txt
```

```bash
bash$ echo t?.sh
```

```text
t2.sh
```

## Examining Linux command execution and file access

### Executing Linux binaries and reading system files through command interpretation

```bash
date
```

```text
Sat Nov 28 17:37:04 IST 2026
```

```bash
dat?
```

```text
Zsh: no matches found: dat?
```

```bash
which date
```

```text
/bin/date
```

```bash
cat /bin/date
```

```bash
/bin/date
```

```bash
bash /bin/date
```

```bash
cd /etc/
```

```bash
ls
```

```bash
file passwd
```

```text
passwd: ASCII text
```

```bash
file date
```

```text
date: cannot open `date' (No such file or directory)
```

```bash
file /bin/date
```

```text
/bin/date: Mach-O universal binary with 2 architectures: [x86_64:Mach-O 64-bit executable x86_64] [arm64:Mach-O 64-bit executable arm64]
/bin/date (for architecture x86_64):    Mach-O 64-bit executable x86_64
/bin/date (for architecture arm64): Mach-O 64-bit executable arm64
```

### Figure 9.1 – Reading system account entries locally

```bash
cat passwd
```

```bash
pwd
```

```text
/etc
```

```bash
cat /etc/passwd
```

## Testing direct file-read commands against WAFs

### Figure 9.2 – Application response

```text
This works!
```

### Figure 9.3 – Forbidden response

```text
403 Forbidden
```

## Applying shell globbing to bypass web application firewalls

### Bypassing custom WAF rules through globbed command injection

Recorded application response:

```text
The action you just performed triggered the security solution
```
