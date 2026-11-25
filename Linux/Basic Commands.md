#Commands

https://blog.cyberdesserts.com/linux-basics-for-hackers/
https://www.geeksforgeeks.org/linux-unix/networking-commands-in-linux/
https://www.redhat.com/en/blog/linux-commands-to-know
### 1. ls

The `ls` command lists directory contents, displaying files and subdirectories within a specified path. It exposes metadata such as permissions, ownership, size, and modification timestamps by reading the directory's inode data blocks.

**Properties:**

- `-l`: Long listing format; displays file type, permissions, hard link count, owner, group, size, and last modification time.
- `-a`: Includes hidden entries; forces the directory stream reader to include files starting with a dot (`.`), bypassing the default structural filter.
- `-h`: Human-readable; scales byte counts to automated suffixes (K, M, G) using base-2 arithmetic.    
- `-R`: Recursive execution; forces sequential directory tree traversals.

```
ls -Ra /path/to/dir
```

### 2. pwd

The `pwd` (Print Working Directory) command outputs the absolute path of the current shell environment's working directory from the root directory (`/`), resolving the active shell context's tracking registers.

**Properties:**

- `-P`: Physical mapping; resolves all symbolic links to display the definitive, actual physical directory path on the storage volume.
    
- `-L`: Logical mapping; preserves symbolic links within the path output, utilizing the shell's tracking environment variables.

```
pwd -P
```

### 3. cd

The `cd` (Change Directory) command overrides the current shell context's working directory environment variable (`$PWD`), moving the process's operational focus to a specified absolute or relative path target.

**Properties:**

- `~`: Shell shortcut resolving directly to the current user's defined home directory environment variable (`$HOME`).
    
- `-`: Shell tracking variable shortcut that toggles execution back to the immediate previous working directory (`$OLDPWD`).
    
- `..`: Relative path operator resolving to the parent directory node of the current tracking directory.

```
cd /var/www/html
```

### 4. mkdir

The `mkdir` (Make Directory) command instantiates one or more new directory nodes within the filesystem structure, allocating a new directory file and its initial default entries (`.` and `..`).

**Properties:**

- `-p`: Parent directory allocation; suppresses errors if directory nodes exist and automatically provisions missing intermediary parent directories along the path.
    
- `-m`: Permissions mask override; defines explicit octal permissions access bits (e.g., `755`) for the newly provisioned directory during the instantiation syscall.

```
mkdir -p /path/to/target_folder/new_folder
```

### 5. rmdir

The `rmdir` (Remove Directory) command executes a deletion system call on specified directory nodes. This system operation strictly requires the target directory node to contain zero sub-allocations or files.

**Properties:**

- `-p`: Parent deletion processing; sequentially evaluates and removes parent directories up the path chain if they are rendered completely empty by the child directory deletion.

```
rmdir -p /path/to/empty_target_folder
```

### 6. rm

The `rm` (Remove) command unlinks filesystem entries, decreasing the inode reference link count and marking target data blocks as unallocated space when the reference count drops to zero.

**Properties:**

- `-r` / `-R`: Recursive evaluation; traverses directory trees to unmap files and directories sequentially from the bottom up.
    
- `-f`: Force flag; ignores non-existent target errors and suppresses all interactive confirmation alerts by overriding default alias safety traps.
    
- `-i`: Interactive mode; forces the binary to pause execution and prompt the standard input stream for explicit confirmation before finalizing an unlinking syscall.

```
rm -rf folder-name
```

### 7. cp

The `cp` (Copy) command duplicates source files or directories to a specified destination target, opening a new file descriptor, writing identical data payloads into newly mapped storage blocks, and instantiating a distinct inode.

**Properties:**

- `-R`: Recursive execution; captures the complete sub-directory matrix and file trees for duplication at the destination path.
    
- `-p`: Attribute preservation; duplicates the source file's original modification timelines, access bits, ownership permissions, and access control flags onto the new target entry.
    
- `-i`: Interactive safety; forces an execution block and prompts for confirmation if the target path maps to an existing file that would be overwritten.

```
cp -R /path/to/folder /target/path/to/folder_copy
```

### 8. mv

The `mv` (Move) command relocates filesystem records or renames paths. If the destination lives on the same partition, it simply updates the directory reference maps without altering the underlying data block locations on the storage hardware.

**Properties:**

- `-f`: Force execution; automatically overwrites any existing file at the target path without presenting interactive confirmation prompts.
    
- `-i`: Interactive guard; prompts the terminal for confirmation if the execution path triggers a destructive overwrite of an existing file.
    
- `-n`: No-clobber parameter; prevents the command from overwriting any pre-existing file at the destination path, silently aborting the operation for that specific node.

```
mv /original/path/file1.txt /new/file/directory/
```

### 9. touch

The `touch` command alters the access and modification timestamps of a specified file structure via the kernel timing interfaces, or instantiates a new zero-byte empty file if the target identifier does not exist.

**Properties:**

- `-a`: Access-time filter; alters exclusively the access time (`atime`) metadata field of the file's target inode structure.
    
- `-m`: Modification-time filter; updates exclusively the modification time (`mtime`) metadata field of the target inode structure.
    
- `-c`: No-create parameter; suppresses the default execution pathway that instantiates an empty file if the target file path is missing.

```
touch file.txt
```

### 10. file

The `file` command examines a target file's underlying binary magic numbers, filesystem structural elements, and internal headers to identify and output its true file type format, independent of its alphanumeric file extension.

**Properties:**

- `-b`: Brief presentation mode; suppresses the inclusion of the target filename prefix within the standard output stream lines.
    
- `-i`: MIME type extraction; outputs the definitive specification-compliant MIME type and character encoding strings instead of standard text descriptions.
    
- `-L`: Symbolic link resolution; forces the evaluation engine to follow symlinks to evaluate the true physical file payload target.

```
file hostinger_sym.txt
```

### 11. zip & unzip

The `zip` command compresses files into a compressed archive structure, while `unzip` decompresses and restores the compressed file blocks from an existing archive back to its raw operational state.

**Properties:**

- `-r` (zip): Recursive operation; captures full directory paths and file matrices into the compression processing queue.
    
- `-e` (zip): Stream encryption; prompts the execution terminal for a cryptographic passphrase to encrypt the resulting archive layout.
    
- `-l` (unzip): List archive; reads and outputs the interior directory schema, file sizing metrics, and compression metadata without writing data to the disk.
    
- `-d` (unzip): Target redirection; specifies the exact destination directory path where extracted file outputs must be generated.

```
zip -r archive.zip /path/to/folder && unzip archive.zip
```

### 12. tar

The `tar` (Tape Archive) command serializes multiple separate file instances and directories into a single unified archive byte stream (a tarball), frequently piping the data payload through compression utilities like `gzip` or `bzip2`.

**Properties:**

- `-c`: Create mode; instructs the binary to instantiate a brand-new archive container stream.
    
- `-x`: Extract mode; extracts data payloads from an archive, reallocating the structural assets back onto the filesystem.
    
- `-f`: File target specifier; explicitly designates the archive filename or system stream target (must be placed directly before the file parameter).
    
- `-z`: Filter integration; pipes the archive stream directly through the `gzip` compression engine for compression or decompression.

```
tar -czf archive.tar.gz file1.txt file2.txt
```

### 13. nano, vi, & jed

These terminal-based text editors modify the raw contents of files directly within the standard shell environment without requiring a graphical user interface, locking file handles inside memory during active modifications.

**Properties:**

- `+line`: Line positioning parameter; shifts the initial cursor execution matrix directly to the designated numerical line index upon opening.
    
- `-R` (vi): Read-only context; handles the file descriptor with strict read restrictions to prevent unintended file modifications.

```
nano file.txt
```

### 14. cat

The `cat` (Concatenate) command reads sequential file streams, writing their raw character data directly to the standard output (stdout) or redirecting the aggregated stream to a target destination.

**Properties:**

- `-n`: Line enumeration; prepends a sequential line number to every line emitted to the standard output stream.
    
- `-b`: Non-empty numbering; numbers lines matching character payloads while completely skipping blank spacing lines during output formatting.
    
- `-s`: Squeeze spacing; condenses consecutive empty lines down into a single blank line stream during processing.

```
cat file1.txt file2.txt > target.txt
```

### 15. grep

The `grep` command parses text streams or files using basic or extended regular expressions, isolating and outputting only the lines that match the defined search pattern.

**Properties:**

- `-i`: Case insensitivity; forces the pattern evaluation engine to match characters uniformly regardless of casing constraints.
    
- `-v`: Inversion filtering; rejects matching lines, outputting exclusively the text strings that do not contain the specified search pattern.
    
- `-r` / `-R`: Recursive discovery; searches files across all subdirectories underneath the targeted path parameter.
    
- `-n`: Line index prefixing; anchors the output lines with their corresponding exact line number location inside the source file.

```
ls | grep "file.txt"
```

### 16. sed

The `sed` (Stream Editor) command executes non-interactive text transformations, modifications, and pattern parsing on an input stream or file using specified editing scripts.

**Properties:**

- `-i`: In-place editing; modifies the target source file directly on disk instead of routing the updated stream output to standard stdout.
    
- `-e`: Expression array; allows multiple distinct transformation script commands to run sequentially against the text stream.
    
- `-n`: Suppression mode; stops the automatic line-by-line printing process, forcing output exclusively when the script calls an explicit print operator.

```
sed 's/red/blue/' colors.txt
```

### 17. head

The `head` command processes a file or data stream from the beginning, truncating the output to display only the initial segment of lines or explicit byte counts.

**Properties:**

- `-n`: Line constraints; overrides the default ten-line output setting to process the exact number of leading lines requested.
    
- `-c`: Byte constraints; forces the stream reader to cease execution precisely after emitting the specified raw byte count.

```
head -n 5 file.txt
```

### 18. tail

The `tail` command outputs the final segment of lines or byte streams from a file, and can actively block the shell to stream new appending data lines in real time as they are written.

**Properties:**

- `-f`: Active stream tracking; blocks execution to follow the file descriptor, rendering new log insertions in real time as they append to disk.
    
- `-n`: Line constraints; defines the explicit number of trailing data lines to parse out from the end of the target stream.
    
- `-c`: Byte constraints; outputs the exact final byte count specified from the terminal parameters.

```
ping -c 10 8.8.8.8 | tail -n 5
```

### 19. awk

The `awk` command invokes a programmable text-scanning and processing language designed for advanced data extraction, column filtering, and structural report generation from text datasets.

**Properties:**

- `-F`: Field separator modifier; defines the structural internal delimiter string (such as commas or colons) used to break data lines into positional variable tokens.
    
- `-v`: Variable assignment; initializes and maps an internal program variable with an external shell token before script execution begins.

```
awk -F':' '{ total += $2; students[$1] = $2 } END { average = total / length(students); for (student in students) if (students[student] > average) print student }' score.txt
```

### 20. sort

The `sort` command evaluates lines of text from files or standard input streams, reorganizing their sequence alphabetically, topographically, or numerically.

**Properties:**

- `-n`: Numeric evaluation; converts numeric characters into baseline values to sort lines by true value magnitude instead of literal string patterns.
    
- `-r`: Reversal logic; inverts the output sorting layout from ascending order directly to descending order.
    
- `-k`: Key constraints; isolates sorting operations to specific structural data columns based on field separation rules.
    
- `-u`: Unique filtering; suppresses duplicate lines, outputting only the initial unique occurrence of sorted data blocks.

```
sort -n file.txt
```

### 21. cut

The `cut` command parses character columns, byte locations, or delimited fields out of individual data lines from a file or incoming text stream.

**Properties:**

- `-d`: Delimiter definition; overrides the default tab character rule to parse fields using a custom designated delimiter string.
    
- `-f`: Field extraction layout; isolates and extracts specific numeric target columns or column ranges out of the parsed data fields.
    
- `-c`: Character constraints; extracts a rigid array of characters based on explicit sequential string index positions.

```
cut -d',' -f3-5 list.txt
```

### 22. diff

The `diff` command executes a line-by-line comparison of two distinct data sets or file states, outputting the exact structural variances required to make the assets identical.

**Properties:**

- `-u`: Unified format; generates an optimized, consolidated output showing altered lines alongside contextual surrounding text rows (the standard patching format).
    
- `-i`: Case isolation; ignores alphabetical casing variations during individual line text comparisons.
    
- `-w`: White-space isolation; suppresses evaluation changes caused entirely by white-space differences or tab spacing shifts.

```
diff -c 1.txt 2.txt
```

### 23. tee

The `tee` command acts as a stream splitter, reading data from standard input and writing it simultaneously to standard output and to one or more specified files on disk.

**Properties:**

- `-a`: Append optimization; prevents file overwriting, configuring the engine to append data directly onto the end of the designated file.
    
- `-i`: Interrupt override; instructs the binary to ignore standard interrupt signals (`SIGINT`), ensuring stream writes complete even if terminal processes abort.

```
ping 8.8.8.8 | tee -a test_network.txt
```

### 24. locate

The `locate` command executes rapid filename matching queries against a precompiled local system index database (`locatedb`), bypassing real-time disk scanning.

**Properties:**

- `-i`: Case insensitivity; drops string case rules when evaluating database records against the query parameter.
    
- `-r`: Regex pattern support; shifts the matching algorithm from simple sub-string checks to advanced regular expression testing.
    
- `-n`: Limit constraints; caps the total number of matching database results returned to the active terminal window.

```
locate -i filename.txt
```

### 25. find

The `find` command traverses real-time directory trees to identify files and directories that match user-defined conditional expressions, such as specific names, sizes, permissions, or modification dates.

**Properties:**

- `-name`: Filename query; evaluates filenames using basic shell wildcard matching rules.
    
- `-type`: Node constraint; restricts matching evaluation to concrete filesystem types, such as files (`f`), directories (`d`), or symlinks (`l`).
    
- `-mtime`: Modification range; evaluates files modified within an exact window of days relative to system execution time.
    
- `-exec`: Command binding; pipes matching file path discoveries directly into an external command processing block.

```
find /path/to/folder -type f -name "file.txt"
```

### 26. sudo

The `sudo` (Superuser Do) command validates user authentication and authorization rules against the system's `/etc/sudoers` policy file to execute a specified command with elevated security privileges.

**Properties:**

- `-u`: User context modifier; executes the specified command payload under the context of a different designated user instead of root.
    
- `-i`: Login shell execution; runs a login shell configuration for the target user, instantiating their exact environment variables and directory mappings.
    
- `-E`: Environment preservation; forces the runtime engine to pass the current user's active environment variables directly into the privileged execution block.

```
sudo nano file.txt
```

### 27. su & whoami

The `su` (Switch User) command initiates a new nested shell session under the security context of a target user account, while `whoami` queries the kernel to print the active user string tied to the current shell's process ID.

**Properties:**

- `-` / `-l` (su): Enforces a complete login environment simulation for the target user, pulling clean profiles, environment variables, and path allocations.
    
- `-c` (su): Single execution parameter; routes an explicit command payload to the target user shell environment and drops the session immediately upon completion.

```
su - root
```

### 28. chmod

The `chmod` (Change Mode) command overrides the file system permissions of a file or directory, modifying read, write, and execute bits for the owner, group, and global scopes.

**Properties:**

- `-R`: Recursive modifications; processes permission bit adjustments across all underlying nested file entities and subfolders.
    
- `--reference`: Permission copying; queries the exact permission structure of a model template file and mirrors those bits onto the destination file.

```
chmod 744 file1.txt
```

### 29. chown

The `chown` (Change Owner) command reassigns the primary user ownership and group associations of a target filesystem node.

**Properties:**

- `-R`: Recursive reassignments; changes owner and group ownership across all interior directory structures and embedded files.
    
- `-h`: Symlink management; changes ownership properties directly on a symbolic link file instead of resolving the path to modify the endpoint file target.

```
chown admin-vps:developers file1.txt
```

### 30. useradd, passwd, & userdel

The `useradd` command creates a new local user account structure, `passwd` manages the encrypted hashing strings used for user authentication, and `userdel` purges user identities and their home directory allocations from the operating system configuration.

**Properties:**

- `-m` (useradd): Home provisioning; automatically instantiates a dedicated user home directory folder structure populated with default skeleton configs.
    
- `-s` (useradd): Shell assignment; sets the absolute path for the user's default command-line login shell interface (e.g., `/bin/bash`).
    
- `-l` (passwd): Account lockdown; locks out an account profile by appending an invalidator character directly into the system's encrypted shadow password file string.
    
- `-r` (userdel): Total purging; deletes the target user record while recursively destroying their home directory folder and corresponding mail spool.

```
sudo useradd -m newuser && sudo passwd newuser
```

### 31. df

The `df` (Disk Free) command queries mounted filesystems to display accurate metrics regarding total allocated capacity, currently consumed blocks, and available storage space.

**Properties:**

- `-h`: Human-readable formatting; scales tracking calculations to automated base-2 suffixes (GB, MB) for scannable review.
    
- `-T`: File system typing; includes an explicit data column defining the structural engineering format (e.g., ext4, xfs, btrfs) of each mounted storage partition.
    
- `-i`: Inode tracking allocation; shifts metrics from block consumption arrays to evaluate remaining available filesystem inode table slots.

```
df -h
```

### 32. du

The `du` (Disk Usage) command recursively parses specified directory paths to summarize the actual storage blocks consumed by files and nested subdirectories on disk.

**Properties:**

- `-sh`: Summary format; aggregates the total storage allocation metric for the targeted directory path into a single human-readable byte total.
    
- `-d` / `--max-depth`: Depth limits; restricts directory tree traversal reporting to a specific numerical level threshold beneath the initial path parameter.

```
du -sh /var/log
```

### 33. top

The `top` command provides an automated, continuously updating real-time view of running processes, CPU consumption, memory allocation, and kernel scheduling statistics.

**Properties:**

- `-p`: Process tracking filter; restricts telemetry capturing exclusively to specified numeric process identifier (PID) targets.
    
- `-d`: Refresh control; sets the exact interval delay in seconds between real-time screen data recalculations.
    
- `-u`: User context filter; isolates monitoring views to show only processes owned by a specified system user profile.

```
top -u root
```

### 34. htop

The `htop` command renders an interactive, ncurses-based real-time process monitoring interface that supports resource tracking, visual meters, and execution tree grouping.

**Properties:**

- `-d`: Refresh interval modifier; configures the update frequency tracking speeds in tenths of a second.
    
- `-u`: User isolation tracking; limits the interactive display list to active processes originating from a specific target user.

```
htop
```

### 35. ps

The `ps` (Process Status) command prints a static, point-in-time snapshot containing specific metadata for active processes running within the current system state.

**Properties:**

- `-e` / `-A`: Universal capturing; instructs the system process parser to capture every running process across the entire OS space.
    
- `-f`: Full-format rendering; exposes comprehensive parameter details including Parent Process IDs (PPID), system start times, and command string inputs.
    
- `-u`: User process isolation; filters the snapshot list to show only running instances associated with a designated user account name.

```
ps -A
```

### 36. uname

The `uname` (Unix Name) command queries the operating system kernel to retrieve vital architectural metadata, including kernel compilation versions, node hostnames, and hardware processor types.

**Properties:**

- `-a`: Universal output mapping; dumps all available kernel system information parameters into a single space-separated output string.
    
- `-r`: Release extraction; extracts the precise version string of the currently loaded and running kernel architecture.
    
- `-m`: Architecture evaluation; outputs the physical binary compilation platform constraints of the underlying machine hardware (e.g., `x86_64`, `aarch64`).

```
uname -a
```

### 37. hostname

The `hostname` command reads or alters the system's network identification name stored within the kernel configuration space.

**Properties:**

- `-i`: Local network address resolution; outputs the distinct network IP addresses bound locally to the system host identifier mapping.
    
- `-I`: Universal address mapping; extracts all functional network interface IP addresses configured on the host routing structures, bypassing DNS resolution loops.
    
- `-A`: Fully Qualified Domain Name (FQDN) resolution; displays the complete network name identity string after traversing local and network domain lookups.

```
hostname -A
```

### 38. time

The `time` command tracks the precise performance footprint of an executed process, outputting elapsed real-world duration, user CPU execution time, and system kernel CPU time.

**Properties:**

- `-p`: POSIX formatting specification; enforces a standard three-line tracking layout output format containing explicit `real`, `user`, and `sys` elapsed metrics.

```
time ls -la
```

### 39. systemctl

The `systemctl` command interacts with the `systemd` initialization system to control system daemons, inspect state machines, and manage system service states.

**Properties:**

- `list-unit-files`: System scanning tool; displays the structural configuration state data for all service units registered on the operating system storage nodes.
    
- `--type`: Component filter; restricts state scanning loops to explicit target blocks like `service`, `mount`, or `socket`.

```
sudo systemctl list-unit-files --type service --all
```

### 40. watch

The `watch` command wraps a target command execution loop inside an automated timer, executing it at uniform intervals while refreshing the terminal display to highlight delta updates.

**Properties:**

- `-n`: Timer interval modifier; sets the execution frequency delay parameter in seconds between running commands.
    
- `-d`: Delta illumination mapping; visually highlights the characters that changed on screen from the previous command iteration.
    
- `-t`: Header suppression; strips out the execution timeline banner and interval counters to maximize terminal viewing space.

```
watch -n 5 netstat
```

### 41. jobs

The `jobs` command monitors and lists the execution states of asynchronous tasks or suspended processes managed within the current shell session boundary.

**Properties:**

- `-l`: PID amplification; includes the explicit system process identifier numbers within the job tracking summary display lines.
    
- `-r`: Operational status filter; displays only the subset of background tasks currently executing inside the processor channels.
    
- `-s`: Suspended status filter; limits listings to show only background processes that are in a stopped or paused condition.

```
jobs -l
```

### 42. kill

The `kill` command routes an exact POSIX inter-process communication signal (such as termination or process death instructions) to target process identifiers (PIDs).

**Properties:**

- `-15` (SIGTERM): Graceful termination instruction; requests the target process to free its memory space, close active database sockets, and shut down cleanly.
    
- `-9` (SIGKILL): Forceful kernel-level termination; instantly terminates process execution at the CPU scheduler layer without giving the process a chance to run cleanup workflows.
    
- `-l`: Signal reference mapping; outputs a text map index of all numeric signal configurations supported by the system architecture.

```
kill -9 1234
```

### 43. shutdown

The `shutdown` command broadcasts warning messages across open terminal sessions and schedules a controlled system halt, power-off sequence, or reboot cycle.

**Properties:**

- `-h`: Power-off directive; specifies that the system must safely park filesystems, halt running services, and cut power to the main motherboard.
    
- `-r`: Reboot directive; triggers a clean software restart cycle immediately following system file system unmounting operations.
    
- `-c`: Operational cancellation; aborts a previously scheduled shutdown or reboot execution countdown timer.

```
shutdown -r +5
```

### 44. ping

The `ping` command transmits ICMP Echo Request messages to an IP address or hostname to determine network availability and calculate round-trip packet latency.

**Properties:**

- `-c`: Packet count limit; configures the engine to terminate network testing automatically after executing the specified number of transmissions.
    
- `-i`: Interval delay modifier; reconfigures packet transmission wait times in seconds between sequential network checks.
    
- `-s`: Packet payload definition; modifies the raw data byte payload size included within the ICMP request container.

```
ping -c 15 -i 2 google.com
```

### 45. wget

The `wget` command acts as a non-interactive, network-based file downloader capable of parsing HTTP, HTTPS, and FTP protocols to retrieve remote web resources directly to disk.

**Properties:**

- `-O`: File redirection target; renames the incoming file payload, writing it to disk under the specified filename or path.
    
- `-c`: Stream resumption optimization; reads the local partial byte configuration of an incomplete download to resume data transfers from where they dropped.
    
- `-q`: Quiet execution parameter; suppresses all download progress tracking data and log messages from printing to stdout.

```
wget https://wordpress.org/latest.zip
```

### 46. cURL

The `curl` command executes advanced data transfers across an array of supported network protocols, facilitating low-level API interaction via custom headers, request methods, and payload streams.

**Properties:**

- `-X`: HTTP verb override; defines the explicit request method (such as `POST`, `PUT`, `DELETE`, `PATCH`) for API processing blocks.
    
- `-H`: Header injection parameter; appends precise HTTP header key-value arrays (e.g., authentication tokens or MIME specifications) onto request packets.
    
- `-d`: Data payload buffer; passes literal data string parameters directly into the outbound HTTP request payload body.
    
- `-I`: Header extraction tracking; instructs the application to execute a query that returns exclusively the server's network response header fields.

```
curl -X GET https://api.example.com/endpoint
```

### 47. scp

The `scp` (Secure Copy) command uses the Secure Shell (SSH) protocol framework to encrypt and replicate file assets moving across distinct remote nodes over a network.

**Properties:**

- `-P`: Network port parameter; overrides standard SSH default communication port rules to connect via a custom designated server port.
    
- `-r`: Recursive sync mapping; enables full structural data path and subdirectory captures for cross-host copying operations.
    
- `-C`: Network compression optimization; forces data streams to undergo gzip encryption compression during active transmission passes to improve network speeds.

```
scp file1.txt root@185.185.185.185:/path/to/folder
```

### 48. rsync

The `rsync` command implements an incremental file transfer algorithm to synchronize file structures across local paths or network systems, verifying file deltas to minimize data transmission.

**Properties:**

- `-a`: Archive configuration; a combination flag that preserves file access rights, symbolic links, user/group identities, and modification timelines recursively.
    
- `-z`: Compression parameter; applies real-time data compression optimization loops during network data streaming.
    
- `--delete`: Mirror synchronization; purges files out of the destination target path if they no longer exist inside the source master collection.

```
rsync -avz /path/to/local/folder/ vps-user@185.185.185.185:/path/to/remote/folder/
```

### 49. ip

The `ip` command manages local network configurations, allowing administrators to manipulate routing logic, view layer-2 interfaces, and bind addresses to network controllers.

**Properties:**

- `address`: IP configuration controller object; manages network layer identifier links and interface bindings.
    
- `link`: Hardware link controller object; toggles interface operational states (such as switching links online or offline) and alters hardware MAC values.
    
- `route`: Routing engine controller object; alters and queries internal static kernel gateway routing tables.

```
ip address show
```

### 50. netstat

The `netstat` (Network Statistics) command reports active network socket connections, listening port status configurations, routing tables, and interface traffic metrics.

**Properties:**

- `-t`: TCP filter tracking; limits output to show only active Transmission Control Protocol socket links.
    
- `-u`: UDP filter tracking; limits output to show only active User Datagram Protocol socket data blocks.
    
- `-l`: Listening state parameter; displays network sockets currently awaiting inbound connection requests.
    
- `-n`: Numeric address translation override; stops DNS or service name resolution loops, forcing outputs to show raw numerical IP addresses and ports.
    
- `-p`: PID process mapping; displays the exact process ID and application name owning the target socket handle.

```
netstat -tuln
```

### 51. traceroute

The `traceroute` command maps the network topology path between the local host and a remote target by systematically incrementing the Time-To-Live (TTL) field of outgoing diagnostic packets.

**Properties:**

- `-n`: Name resolution suppression; prevents the engine from executing slow reverse-DNS lookup loops against hop IP identifiers.
    
- `-m`: Hop threshold constraint; configures the maximum absolute path limit for TTL verification rounds before halting discoveries.
    
- `-w`: Wait timer control; specifies the exact maximum timeout window in seconds to wait for downstream router responses.

```
traceroute google.com
```

### 52. nslookup

The `nslookup` command interacts with configured Domain Name System (DNS) servers to perform specific forward or reverse mapping queries for domain names and IP addresses.

**Properties:**

- `-type=`: Record specification definition; directs domain parsing routines to filter for precise DNS records like `MX`, `TXT`, `A`, or `AAAA`.

```
nslookup -type=MX example.com
```

### 53. dig

The `dig` (Domain Information Groper) command runs DNS lookups to capture comprehensive, structural raw output responses directly from name server nodes.

**Properties:**

- `+short`: Output minimization format; strips out system headers, diagnostic metadata, and statistics to return only the raw record target value.
    
- `-x`: Reverse lookup verification; automatically structures a reverse lookup query to resolve an IP address back to a valid domain identity string.

```
dig MX domain.com
```

### 54. history

The `history` command parses the current shell session's persistent execution buffer to output the sequential log of previously executed commands.

**Properties:**

- `-c`: History buffer purging; instantly wipes the active terminal shell's memory execution list cache.
    
- `-d`: Target deletion processing; removes an explicit command line event record from the history index list based on its numeric position.

```
!145
```

### 55. man

The `man` (Manual) command displays reference documentation, operational syntax rules, and configuration flags for commands, libraries, and kernel structures.

**Properties:**

- `-k`: Keyword lookup; searches system description strings across all available manual indices to generate a list of matching commands.
    
- `-f`: Command summarizing; matches exact command strings to emit a short description detailing what the tool does.

```
man 3 ls
```

### 56. echo

The `echo` command prints character strings or evaluated environment variable values directly to the standard output stream.

**Properties:**

- `-n`: Newline truncation parameter; stops the binary from appending a trailing newline character at the end of the printed string output.
    
- `-e`: Escape sequence execution; activates full evaluation support for backslash-escaped characters (such as tab indents `\t` or line breaks `\n`).

```
echo "Hello World" > file.txt
```

### 57. ln

The `ln` command registers a link record within the file system structure, allowing multiple names or relative paths to resolve directly back to a single targeted physical file.

**Properties:**

- `-s`: Symbolic link creation; creates a soft link file containing a path reference string pointing to the master target file, across partition lines if necessary.
    
- `-f`: Overwrite validation; automatically removes pre-existing shortcut entries matching the target path identity before generating the link record.

```
ln -s target.txt shortcut.txt
```

### 58. alias & unalias

The `alias` command creates a custom string shortcut that triggers a pre-defined command string in the shell, while `unalias` deletes the association from the active session memory.

**Properties:**

- `-p`: Configuration output layout; dumps all active alias mappings registered in the current environment context into a reusable text configuration schema.
    
- `-a`: Complete purge macro (unalias); clears all custom alias definitions out of the active shell context execution list.

```
alias k='kill'
```

### 59. cal

The `cal` command outputs a standard text-formatted calendar layout for a specified month, current period, or designated calendar year.

**Properties:**

- `-3`: Three-month display scope; changes viewport tracking layout to show the immediate past month, the current month, and the coming month simultaneously.
    
- `-y`: Annual viewport transformation; forces the rendering layout engine to output a complete twelve-month calendar tracking block for the chosen year parameters.

```
cal -3
```

### 60. apt & dnf

These advanced package management tools automate the resolution of software dependencies, tracking down binary packages from upstream software repositories to handle installation, updates, and package purging on Linux distributions.

**Properties:**

- `install`: Execution package subcommand; downloads, verifies hashes, and unpacks explicit binary package sets into local system run paths.
    
- `remove`: Deletion package subcommand; uninstalls a targeted program binary array while keeping configuration files intact.
    
- `purge` / `autoremove`: Advanced cleanup subcommands; purges configurations or uninstalls orphaned dependencies left behind by deleted applications.
    
- `-y`: Automatic confirmation flag; answers yes to all installation prompts, allowing updates to complete non-interactively without user intervention.

```
sudo apt install vim
```