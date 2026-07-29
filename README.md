# editline Port for z/OS

This is a port of editline (command line editing library) to z/OS using the zopen build system.

## About editline

Editline is a small line editing library with a compatible API to the GNU Readline library. It provides line editing and history functions for interactive command-line programs.

- **Version**: 1.17.2
- **License**: BSD-style license
- **Homepage**: https://github.com/troglobit/editline
- **Repository**: https://github.com/troglobit/editline

## Features

- Line editing with Emacs-style key bindings
- Command history
- Tab completion support
- ANSI arrow key support
- Lightweight alternative to GNU Readline

## Building

This port uses the zopen build system:

```bash
zopen build
```

## Dependencies

- autoconf
- automake
- libtool
- make
- zoslib

## Installation

After building, install with:

```bash
zopen install
```

## Usage

Include the editline header in your C code:

```c
#include <editline.h>

int main(void) {
    char *line;
    
    while ((line = readline("prompt> ")) != NULL) {
        if (*line) {
            add_history(line);
            /* process line */
        }
        free(line);
    }
    
    return 0;
}
```

Link with `-leditline`.

## Testing

Run tests with:

```bash
zopen check
```

## Known Issues

- Terminal handling may differ on z/OS
- Some key bindings may not work as expected

## Contributing

Contributions are welcome! Please see CONTRIBUTING.md for guidelines.

## License

This port maintains the original BSD-style license from editline.
