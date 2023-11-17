
# Directory Scanning and Exposure

This guide focuses on techniques and tools for directory scanning and exposure, using `example.com` for practical command examples and exposing dangerous files such as `.git`.

## Table of Contents
- [Techniques and Tools](#techniques-and-tools)
- [Command Examples](#command-examples)
- [Cheatsheet for Common Variations](#cheatsheet-for-common-variations)
- [Dangerous Files to Check For](#dangerous-files-to-check-for)

---

## Techniques and Tools
- **Techniques**: Brute force directory and file name guessing.
- **Tools**: DirBuster, Dirsearch, GoBuster.

## Command Examples

### DirBuster
- **Command**: 
  ```bash
  java -jar DirBuster-1.0-RC1.jar -u http://example.com -t 100 -l /path/to/wordlist.txt -e php,html
  ```
- **Explanation**: This command uses DirBuster to search for directories and files on `example.com`, specifying a wordlist and extensions.

### Dirsearch
- **Command**: 
  ```bash
  dirsearch -u http://example.com -e php,html,js -w /path/to/wordlist.txt --plain-text-report=report.txt
  ```
- **Explanation**: Dirsearch is run against `example.com` to find directories with specific file extensions, outputting the results to a report file.

### GoBuster
- **Command**: 
  ```bash
  gobuster dir -u http://example.com -w /path/to/wordlist.txt -x php,html,txt -o gobuster-results.txt
  ```
- **Explanation**: GoBuster performs a directory search on `example.com`, specifying extensions and saving the output.

## Cheatsheet for Common Variations

- **DirBuster**: 
  - Change number of threads: `-t 50`
  - Recursive search: `-r`
- **Dirsearch**: 
  - Recursive search: `-r`
  - Using a proxy: `--proxy=http://127.0.0.1:8080`
- **GoBuster**: 
  - Ignore certain HTTP status codes: `--ignore-status=404,301`
  - Set a custom User-Agent: `-a 'Mozilla/5.0'`

## Dangerous Files to Check For

- **.git**: Exposed Git repositories can reveal source code or sensitive data.
- **.env**: Environment files often contain sensitive keys or configurations.
- **backup.zip/tar.gz**: Backup files might include entire directories or databases.
- **config.php**: Configuration files for PHP applications may include database credentials.

> **Note**: Always ensure you have legal authorization before conducting any scanning or testing.
