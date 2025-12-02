# CP/M Backup Automation Tool v1.0

A retro-style automated backup utility for CP/M 2.2 and CP/M 3.0 systems.

## 📋 Overview

This project provides a complete backup solution for CP/M systems, allowing users to:
- Scan files in specified user areas and drives
- Copy files with wildcard pattern matching
- Generate detailed backup reports
- Create backup logs for audit trails

## 🗂️ Project Files

1. **BACKUP.BAS** - Microsoft BASIC-80 version (interactive, easy to use)
2. **BACKUP.ASM** - Z80 Assembly version (efficient, true wildcard support)
3. **README.MD** - This documentation file
4. **SESSION.TXT** - Example session transcript

## 🎯 Features

### Core Functionality
- **Wildcard Support**: Backup files matching patterns (*.TXT, *.COM, etc.)
- **Drive/User Area Selection**: Specify source and destination locations
- **Progress Indication**: Real-time feedback during backup operations
- **Error Handling**: Graceful handling of disk full, read/write errors
- **Summary Reporting**: Detailed statistics on completion
- **Log File Generation**: Creates BACKUP.LOG in destination directory

### Safety Features
- Confirmation prompt before starting backup
- Clear error messages for failed operations
- Non-destructive operation (overwrites existing destination files)
- Continues on error rather than aborting

## 🖥️ System Requirements

### Minimum Requirements
- CP/M 2.2 or CP/M 3.0 operating system
- Z80 or 8080 CPU
- At least 32KB RAM
- Two disk drives (or user areas) for source and destination

### Supported Emulators
- **z80pack** - Recommended for testing
- **RunCPM** - Runs on modern systems
- **AltairZ80 (SIMH)** - Full system emulation
- **YAZE-AG** - Yet Another Z80 Emulator
- Real CP/M hardware (Kaypro, Osborne, etc.)

## 🚀 Installation

### Option 1: BASIC Version (Easiest)

#### Step 1: Setup z80pack Emulator

```bash
# Install z80pack (Linux/macOS)
git clone https://github.com/udo-munk/z80pack.git
cd z80pack/cpmsim
make
```

#### Step 2: Prepare CP/M Disk

```bash
cd disks/library
# The A: drive disk image is usually 'cpm2.dsk' or similar
```

#### Step 3: Copy BACKUP.BAS to Disk

```bash
# Use cpmtools to copy file to CP/M disk
cpmcp -f <format> cpm2.dsk BACKUP.BAS 0:BACKUP.BAS
```

Or manually in the emulator:
1. Start z80pack: `./cpmrun`
2. At A> prompt, use PIP or XMODEM to transfer file
3. Save as `BACKUP.BAS`

#### Step 4: Run the Program

```
A>MBASIC BACKUP.BAS
```

### Option 2: Assembly Version (Advanced)

#### Step 1: Assemble the Program

Using MAC80 (CP/M assembler):
```
A>MAC BACKUP.ASM
A>LOAD BACKUP
```

Using modern cross-assembler (zmac):
```bash
zmac BACKUP.ASM
mv zout/backup.cim BACKUP.COM
```

#### Step 2: Transfer to CP/M

Copy BACKUP.COM to your CP/M disk using cpmtools:
```bash
cpmcp -f <format> cpm2.dsk BACKUP.COM 0:BACKUP.COM
```

#### Step 3: Run the Program

```
A>BACKUP
```

## 📖 Usage Instructions

### BASIC Version

The BASIC version provides an interactive interface:

```
A>MBASIC BACKUP.BAS

************************************************
*   CP/M BACKUP AUTOMATION TOOL v1.0          *
*   For CP/M 2.2/3.0 Systems                  *
************************************************

Enter SOURCE drive (e.g., A:, B:, A0:, B1:)
  Source? A:

Enter DESTINATION drive (e.g., B:, B0:)
  Dest  ? B:

Enter file MASK (e.g., *.*, *.TXT, *.COM)
  Mask  ? *.TXT

BACKUP CONFIGURATION:
  Source      : A:
  Destination : B:
  File Mask   : *.TXT

Proceed with backup (Y/N)? Y

Enter filenames to backup (one per line)
Enter blank line when done, or * for all

File #1 (or ENTER to finish): NOTES.TXT
Copying NOTES.TXT ... OK (512 bytes)
File #2 (or ENTER to finish): README.TXT
Copying README.TXT ... OK (1024 bytes)
File #3 (or ENTER to finish): 

Backup operation complete.

==========================================
BACKUP SUMMARY REPORT
==========================================
Source      : A:
Destination : B:
File Mask   : *.TXT

Files Scanned : 2
Files Copied  : 2
Total Bytes   : 1536

==========================================

Writing log to B:BACKUP.LOG ... OK

Backup tool terminated.
```

### Assembly Version

The assembly version has a streamlined interface:

```
A>BACKUP

************************************************
*  CP/M BACKUP AUTOMATION TOOL v1.0           *
*  Z80 Assembly Version                       *
************************************************

Configuration:
  Source: A: (*.*)
  Dest  : B:

Proceed with backup? (Y/N): Y

Scanning for files...

Copying NOTES.TXT ... OK
Copying README.TXT ... OK
Copying PROGRAM.COM ... OK

==========================================
BACKUP SUMMARY
==========================================
Files Scanned : 3
Files Copied  : 3
Total Bytes   : 2800
==========================================

Log written to B:BACKUP.LOG

Backup complete.
```

## 🔧 Configuration

### Modifying Default Settings

#### BASIC Version
Edit lines 410, 480, 550 to change defaults:
```basic
410 IF S$="" THEN S$="A:"     ' Default source
480 IF D$="" THEN D$="B:"     ' Default destination
550 IF M$="" THEN M$="*.*"    ' Default mask
```

#### Assembly Version
Edit the `GET_CONFIG` subroutine (around line 450):
```asm
LD      A,1             ; Drive A (change to 0 for A:, 1 for B:, etc.)
LD      (SRCFCB),A

LD      A,2             ; Drive B
LD      (DSTFCB),A
```

## 📊 File Formats

### Log File Format (BACKUP.LOG)

```
CP/M BACKUP LOG
Source: A: Dest: B:
Files: 3 Bytes: 2800
```

## 🛠️ Troubleshooting

### Common Issues

#### "No files found"
- Check that source drive has files
- Verify drive letters are correct
- Ensure disk is not write-protected

#### "FAILED" during copy
- Destination disk may be full
- Destination disk may be write-protected
- File may be read-only or system file

#### Program won't run
- BASIC version: Ensure MBASIC.COM is available
- Assembly version: Check that .COM file is properly assembled
- Verify sufficient TPA (Transient Program Area) memory

#### "BDOS Error" messages
- Check disk is properly mounted
- Verify file names are valid CP/M format (8.3)
- Ensure sufficient directory space on destination

## 🔬 Technical Details

### Memory Usage
- **BASIC Version**: ~8-12KB (depends on MBASIC version)
- **Assembly Version**: ~2KB (compact and efficient)

### Supported File Types
- All CP/M file types
- Maximum file size: 8MB (CP/M 3.0 limit)
- Works with text and binary files

### CP/M BDOS Calls Used (Assembly)
| Function | Name | Purpose |
|----------|------|---------|
| 1 | CONIN | Console input |
| 2 | CONOUT | Console output |
| 9 | PRINTSTR | Print string |
| 15 | OPEN | Open file |
| 16 | CLOSE | Close file |
| 17 | SFIRST | Search first |
| 18 | SNEXT | Search next |
| 20 | READSEQ | Read sequential |
| 21 | WRITESEQ | Write sequential |
| 22 | MAKE | Create file |

### File Control Block (FCB) Structure
```
Offset  Size  Description
00      1     Drive (0=default, 1=A:, 2=B:, etc.)
01      8     Filename (padded with spaces)
09      3     Extension (padded with spaces)
0C      1     Extent number
0D      1     Reserved
0E      1     Reserved
0F      1     Record count
10      16    CP/M allocation map
20      1     Current record
21-23   3     Random record number
```

## 🎓 Educational Value

This project demonstrates:
- **Retro Computing**: Real CP/M programming techniques
- **Low-level I/O**: Direct BDOS system calls
- **File Management**: FCB-based file operations
- **Z80 Assembly**: Practical 8-bit programming
- **BASIC Programming**: Structured programming on vintage systems

## 📚 Additional Resources

### CP/M Documentation
- [CP/M 2.2 Operating System Manual](http://www.gaby.de/cpm/manuals/archive/cpm22htm/)
- [Digital Research CP/M Documentation](http://www.cpm.z80.de/)
- [CP/M Plus (3.0) Programmer's Guide](http://www.cpm.z80.de/manuals/cpm3-pgr.pdf)

### Emulator Documentation
- [z80pack Documentation](https://github.com/udo-munk/z80pack)
- [RunCPM GitHub](https://github.com/MockbaTheBorg/RunCPM)
- [SIMH CP/M Guide](http://simh.trailing-edge.com/)

### Assembly Language
- [Z80 Instruction Set](http://z80-heaven.wikidot.com/instructions-set)
- [CP/M Assembly Language Programming](http://www.retroarchive.org/cpm/asm/asm_lang_pgmg.pdf)

## 🤝 Contributing

This is an educational/historical project. Feel free to:
- Add new features (incremental backup, compression, etc.)
- Port to other CP/M systems
- Optimize the code
- Improve error handling
- Add user area support
- Implement date/time stamps (CP/M 3.0)

## 📄 License

This project is released into the public domain for educational purposes.
No warranty is provided. Use at your own risk.

## 🎖️ Credits

Created as a demonstration of classic CP/M programming techniques.

Inspired by:
- Digital Research PIP utility
- CP/M BACKUP command
- Classic 1980s backup utilities

## 🔮 Future Enhancements

Possible improvements:
- [ ] Incremental backup based on file dates (CP/M 3.0)
- [ ] Multiple wildcard patterns
- [ ] Dry-run mode
- [ ] Verify option (compare source/dest after copy)
- [ ] Compression support
- [ ] Tape/serial device backup
- [ ] User area support
- [ ] Recursive subdirectory backup (CP/M Plus)
- [ ] Progress bar with percentage
- [ ] Detailed error codes and recovery

## 📞 Support

For questions about CP/M programming:
- Join vintage computing forums
- Visit comp.os.cpm newsgroup
- Check vcfed.org (Vintage Computer Federation)

---

**Remember**: CP/M was the operating system that launched the personal computer revolution. This tool honors that legacy! 💾✨
