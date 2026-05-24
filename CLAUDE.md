```
PROJECT: Shell2Rust Universal Script Converter

OVERVIEW:
Shell2Rust is a comprehensive command-line tool and GUI application that converts any shell script (bash, zsh, fish, dash, ksh, tcsh, csh, PowerShell) into optimized, self-contained Rust binaries. The tool performs static analysis, dependency resolution, and code generation to produce cross-platform executables with zero runtime dependencies.

CORE ARCHITECTURE:

1. PARSER MODULE (src/parser/)
   - Multi-shell lexer supporting all major shell dialects
   - LALR(1) grammar parser with error recovery
   - AST generation with full semantic analysis
   - Handles complex quoting, escaping, heredocs, parameter expansion
   - Supports all shell constructs: functions, loops, conditionals, pipes, redirections
   - Template placeholder resolution (GEN_SCRIPT_REPLACE_*)
   - Header metadata extraction (@Version, @Author, etc.)

2. DEPENDENCY RESOLVER (src/resolver/)
   - Recursive source file following with circular dependency detection
   - Dynamic path resolution using static analysis
   - Smart file classification system with 200+ rules
   - Binary dependency detection and bundling
   - Network resource caching at build time
   - Cross-platform path normalization

3. CODE GENERATOR (src/generator/)
   - Shell-to-Rust AST transformation
   - Memory-embedded resource system
   - Native cross-platform API generation
   - Theme-aware UI component generation
   - Configuration system generation (TOML format)
   - Error handling and logging integration

4. BUILD SYSTEM (src/build/)
   - Cross-compilation for all major platforms
   - Static linking with optimization
   - Binary packaging and distribution
   - Dependency bundling and compression

FILE CLASSIFICATION RULES:

ALWAYS RUNTIME (Never Embed):
- System paths: /proc/*, /sys/*, /dev/*, /tmp/*, /var/log/*
- Cache directories: ~/.cache/*, $HOME/.local/tmp/*
- Process files: *.pid, *.lock, *.sock
- Dynamic content: files modified by script
- Large files: > 50MB
- Sensitive files: *.key, *.pem, *.password
- Monitoring contexts: tail -f, watch, inotifywait

ALWAYS STATIC (Embed):
- Local configs: *.conf, *.config, settings.txt in script directory
- Documentation: README.*, LICENSE.*, *.md
- Data files: *.json, *.yaml, *.toml < 1MB
- Templates and snippets
- Source files for inclusion

CONTEXT DEPENDENT:
- Analyzed by usage pattern, file size, modification detection
- Loop context analysis
- Conditional existence checks
- Write-then-read patterns

SHELL FEATURE SUPPORT:

PARAMETER EXPANSION:
- ${var}, ${var:-default}, ${var:+alt}, ${var:?error}
- ${var#pattern}, ${var##pattern}, ${var%pattern}, ${var%%pattern}
- ${var/pattern/replacement}, ${var//pattern/replacement}
- ${#var}, ${!var}, ${var:offset:length}
- Array support: ${arr[@]}, ${arr[*]}, ${!arr[@]}

COMMAND FEATURES:
- Command substitution: $(command), `command`
- Process substitution: <(command), >(command)
- Arithmetic expansion: $((expression)), $[expression]
- All redirection types: >, >>, <, <<, <<<, <>, >&, |&
- File descriptor manipulation
- Named pipes and FIFO handling

CONTROL STRUCTURES:
- All conditionals: if-elif-else, [[ ]], [ ]
- All loops: for, while, until, select, C-style for
- Case statements with pattern matching
- Functions with local variables and parameters
- Signal handling and trap commands

BUILT-IN COMMANDS:
Native Rust implementations for all shell built-ins:
- cd, echo, printf, test, read, export, source
- pushd, popd, dirs, history
- jobs, bg, fg, kill, wait
- Complete POSIX compliance

CONFIGURATION SYSTEM:

DEFAULT CONFIG STRUCTURE (settings.toml):
```
[ui]
theme = "dracula"  # light|dark|dracula

[build]
targets = ["linux_amd64", "darwin_arm64", "windows_amd64"]
optimize = "size"  # size|speed|debug
strip = true
compress = true

[dependencies]
bundle_dirs = ["lib/", "common/"]
external_bins = ["jq", "curl", "git"]
follow_symlinks = false
max_source_depth = 15

[notifications]
enabled = true
desktop = true

[smtp]
enabled = false
server = "$HOSTNAME"
port = 465
from_email = "no-reply@$HOSTNAME"
from_name = "$USER"
to = ["root@$HOSTNAME"]
subject_prefix = "[{app_name}]"
username = ""
password = ""

[webhooks]
slack = ""
discord = ""
teams = ""
custom = []

[paths]
rust_src_dir = "rustsrc/"
build_dir = "target/"
output_dir = "dist/"

[security]
sandbox = false
validate_paths = true
confirm_deletions = true
```

CLI INTERFACE:

BASIC COMMANDS:
- `shell2rust script.sh` - Generate Rust source in ./rustsrc/
- `shell2rust script.sh --build` - Also compile binaries
- `shell2rust mydir/` - Process directory (separate projects)
- `shell2rust mydir/ --join` - Single app with subcommands
- `shell2rust mydir/ --join script1` - Primary + subcommands

STANDARD FLAGS:
- `--build, -b` - Compile to binaries
- `--wizard, -w` - Interactive dependency resolution
- `--output, -o DIR` - Output directory
- `--help, -h` - Show help
- `--version, -V` - Show version
- `--verbose, -v` - Verbose output
- `--quiet, -q` - Suppress output
- `--config, -c FILE` - Config file
- `--dry-run, -n` - Show what would be done

ADVANCED FLAGS:
- `--secure` - Enable security mode
- `--watch` - Watch mode for development
- `--sandbox` - Sandbox execution
- `--join [primary]` - Multi-script handling

THEME SYSTEM:

THREE BUILT-IN THEMES:
1. DRACULA (default): Dark purple/pink theme
2. DARK: Clean dark theme with blue accents
3. LIGHT: Professional light theme

THEME DETECTION:
- Auto-detect from user configs (.vimrc, VS Code settings)
- System dark/light mode detection
- Terminal color capability detection
- Generated apps include theme switching

UI COMPONENTS:
- Native desktop notifications
- Progress bars and status indicators
- File dialogs and error messages
- Theme-aware syntax highlighting
- Responsive design for all screen sizes

CROSS-PLATFORM SUPPORT:

TARGET PLATFORMS:
- Linux: x86_64, aarch64, armv7
- macOS: x86_64, aarch64 (Apple Silicon)  
- Windows: x86_64, aarch64
- FreeBSD/OpenBSD: x86_64

PLATFORM-SPECIFIC CODE GENERATION:
```
#[cfg(target_os = "linux")]
mod linux_impl;
#[cfg(target_os = "windows")]
mod windows_impl;
#[cfg(target_os = "macos")]
mod macos_impl;
```

BINARY NAMING CONVENTION:
Go-style naming: {name}_{os}_{arch}
- script_linux_amd64
- script_darwin_arm64
- script_windows_amd64.exe

DEPENDENCY MANAGEMENT:

SMART DEPENDENCY DETECTION:
- Static analysis of function calls and commands
- External binary detection and bundling
- Library requirement analysis
- Network resource identification

AUTO-BUNDLING:
- Git operations: git2-rs library or git binary
- Network requests: reqwest crate
- JSON processing: serde_json crate
- File operations: std::fs
- Process management: std::process

OPTIMIZATION STRATEGIES:
- Dead code elimination
- Compile-time evaluation
- Resource deduplication
- Binary size minimization
- Performance optimization per platform

SECURITY FEATURES:

PATH VALIDATION:
Automatic injection of safety checks for rm operations:
- Block dangerous paths: /, /home, /etc, /usr, /var
- Require confirmation for home directory deletion
- Validate file existence and permissions
- Check write permissions before operations

REMOTE CODE EXECUTION HANDLING:
- Detect curl|bash patterns
- Sandbox execution options
- User confirmation for remote scripts
- Download and review workflow

SANDBOXING:
- Optional restricted execution environment
- File system access limitations
- Network access controls
- System call filtering

NOTIFICATION SYSTEM:

NATIVE NOTIFICATIONS:
- Desktop: notify-rust crate for cross-platform
- Email: lettre crate with SMTP support
- Webhooks: reqwest for HTTP POST
- Multiple simultaneous channels

GENERATED NOTIFICATION CODE:
```rust
fn send_notification(title: &str, message: &str) {
    if config.desktop {
        notify_rust::Notification::new()
            .summary(title)
            .body(message)
            .show().ok();
    }
    if !config.email.is_empty() {
        send_email(title, message);
    }
    if !config.webhooks.is_empty() {
        send_webhooks(title, message);
    }
}
```

VERSION MANAGEMENT:

AUTO-VERSION GENERATION:
- Extract version from script headers
- Generate version.txt at build time
- Embed version in binary
- Runtime version file creation when needed

VERSION FORMAT:
- Default: YYYYMMDDHHMM-git
- Configurable format strings
- Git commit integration
- Semantic versioning support

UPDATE SYSTEM:

AUTO-UPDATE MECHANISM:
- Gitea/Forgejo API integration
- GitHub releases support
- Compile-time repository embedding
- Environment variable configuration

UPDATE CODE GENERATION:
```rust
const UPDATE_REPO: &str = env!("SHELL2RUST_REPO", "");

fn check_updates() -> Result<Option<String>, Error> {
    if UPDATE_REPO.is_empty() { return Ok(None); }
    // Implementation for checking latest version
}
```

PROJECT STRUCTURE:

GENERATED RUST PROJECT:
```
rustsrc/
├── src/
│   ├── main.rs              # Entry point
│   ├── config.rs            # Configuration handling
│   ├── notifications.rs     # Notification system
│   ├── shell_runtime.rs     # Shell environment simulation
│   ├── embedded_files.rs    # All sourced files as constants
│   ├── commands/            # Shell command implementations
│   ├── ui/                  # Theme and UI components
│   └── platform/            # Platform-specific code
├── Cargo.toml               # Dependencies and metadata
├── build.rs                 # Build script for embedding
├── settings.toml            # Runtime configuration
├── README.md                # Preserved or generated
├── LICENSE                  # Preserved or generated
└── .gitignore              # Generated
```

BUILD ARTIFACTS:
```
dist/
├── script_linux_amd64
├── script_linux_arm64
├── script_darwin_amd64
├── script_darwin_arm64
├── script_windows_amd64.exe
└── script_windows_arm64.exe
```

TESTING FRAMEWORK:

GENERATED TESTS:
- Behavior comparison tests (shell vs Rust)
- Performance benchmarks
- Cross-platform compatibility tests
- Regression test suite
- Property-based testing for shell semantics

TEST STRUCTURE:
```rust
#[cfg(test)]
mod tests {
    #[test]
    fn test_shell_compatibility() {
        // Compare shell and Rust outputs
    }
    
    #[test]
    fn test_file_operations() {
        // Test file handling
    }
}
```

ERROR HANDLING:

COMPREHENSIVE ERROR SYSTEM:
- Parse errors with line/column information
- Missing dependency warnings
- Unsupported feature notifications
- Runtime error propagation
- Graceful degradation strategies

ERROR TYPES:
```rust
#[derive(Debug, thiserror::Error)]
pub enum ConversionError {
    #[error("Parse error at line {line}, column {col}: {msg}")]
    ParseError { line: usize, col: usize, msg: String },
    #[error("Missing dependency: {dep}")]
    MissingDependency { dep: String },
    #[error("Unsupported feature: {feature}")]
    UnsupportedFeature { feature: String },
}
```

WIZARD SYSTEM:

INTERACTIVE RESOLUTION:
- Dynamic dependency resolution
- Ambiguous file handling
- Security decision prompts
- Configuration generation assistance

WIZARD FLOW:
```
🔍 Dynamic variable reference detected: ${!DB_*}
   Available variables: DB_HOST, DB_PORT, DB_USER
   Action: [Include all] [Select specific] [Skip] [Help]

🔍 External command: mysql --version
   Action: [Bundle binary] [System dependency] [Skip feature] [Help]

🔍 Remote execution: curl url | bash
   Action: [Download & verify] [Sandbox] [Block] [Help]
```

PERFORMANCE OPTIMIZATIONS:

COMPILE-TIME OPTIMIZATIONS:
- Constant folding for shell variables
- Dead code elimination
- Loop unrolling where beneficial
- Inline function expansion

RUNTIME OPTIMIZATIONS:
- Efficient string handling
- Memory-mapped file access
- Parallel execution where safe
- Lazy loading for large resources

DOCUMENTATION GENERATION:

AUTO-GENERATED DOCS:
- README with usage instructions
- Dependency documentation
- Configuration reference
- Changelog generation
- Man page creation

PRESERVED DOCUMENTATION:
- Existing README files
- License preservation
- Header comment extraction
- Help text generation

QUALITY ASSURANCE:

CODE QUALITY:
- Clippy linting integration
- Format checking with rustfmt
- Security audit with cargo-audit
- Performance profiling integration

VALIDATION:
- Shell script syntax validation
- Dependency resolution verification
- Cross-platform build testing
- Regression test execution

DEVELOPMENT WORKFLOW:

WATCH MODE:
- File system monitoring
- Automatic regeneration
- Hot reload for development
- Incremental compilation

CI/CD INTEGRATION:
- GitHub Actions templates
- Cross-platform build matrices
- Release automation
- Binary distribution

EXTENSION SYSTEM:

PLUGIN ARCHITECTURE:
- Custom shell function handlers
- External tool integrations
- Theme system extensions
- Output format plugins

INTEGRATION POINTS:
- Pre/post conversion hooks
- Custom dependency resolvers
- Alternative code generators
- Platform-specific optimizations

DEPLOYMENT:

DISTRIBUTION METHODS:
- Single binary releases
- Package manager integration
- Container image generation
- Installation script creation

PACKAGING:
- Self-extracting executables
- Compressed binary distribution
- Checksums and signatures
- Multi-platform archives

MAINTENANCE:

UPDATE MECHANISMS:
- Automatic version checking
- Background updates
- Rollback capabilities
- Migration assistance

MONITORING:
- Usage analytics (opt-in)
- Error reporting
- Performance metrics
- Feature usage tracking

IMPLEMENTATION REQUIREMENTS:

CORE DEPENDENCIES:
- clap 4.x - CLI argument parsing
- serde 1.x - Configuration serialization
- tokio 1.x - Async runtime
- anyhow 1.x - Error handling
- thiserror 1.x - Error types
- walkdir 3.x - File system traversal
- regex 1.x - Pattern matching
- git2 0.18.x - Git operations
- reqwest 0.11.x - HTTP client
- notify-rust 4.x - Desktop notifications
- lettre 0.11.x - Email sending

DEVELOPMENT TOOLS:
- cargo-cross - Cross compilation
- cargo-audit - Security auditing
- cargo-bloat - Binary size analysis
- cargo-flamegraph - Performance profiling

BUILD REQUIREMENTS:
- Rust 1.70+ - Latest stable
- Cross-compilation toolchains
- Platform-specific linkers
- OpenSSL development libraries

RUNTIME REQUIREMENTS:
Generated binaries have ZERO runtime requirements - completely self-contained.

SUCCESS CRITERIA:
- Converts 95%+ of real-world shell scripts
- Generated binaries run 10-100x faster than shell
- Zero false positives in dependency detection
- Cross-platform compatibility verification
- Production-ready error handling
- Beautiful, responsive UI across all platforms
- Complete documentation and examples
- Comprehensive test coverage
- Single-command build and deployment
```

