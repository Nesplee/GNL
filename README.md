<div align="center">
  <img src=".assets/banner.png" width="100%" alt="get_next_line banner" />

  <p>
    <b>A function that reads a file descriptor one line at a time, no matter the buffer size or how many descriptors are open at once.</b>
  </p>

  <p>
    <a href="https://42lausanne.ch"><img src="https://img.shields.io/badge/42-Lausanne-000000?style=for-the-badge&logo=42&logoColor=white" alt="42 Lausanne" /></a>
    <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
    <img src="https://img.shields.io/badge/Norminette-passing-2ea44f?style=for-the-badge" alt="Norm passing" />
    <img src="https://img.shields.io/badge/grade-112%2F100-5ec8c5?style=for-the-badge" alt="Grade 112/100" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/-Overview-2b3137?style=flat-square" alt="Overview" />
    <img src="https://img.shields.io/badge/-Highlights-2b3137?style=flat-square" alt="Highlights" />
    <img src="https://img.shields.io/badge/-Build%20%26%20Usage-2b3137?style=flat-square" alt="Build & Usage" />
    <img src="https://img.shields.io/badge/-Design%20Notes-2b3137?style=flat-square" alt="Design Notes" />
    <img src="https://img.shields.io/badge/-Project%20Structure-2b3137?style=flat-square" alt="Project Structure" />
    <img src="https://img.shields.io/badge/-Function%20Reference-2b3137?style=flat-square" alt="Function Reference" />
    <img src="https://img.shields.io/badge/-Result-2b3137?style=flat-square" alt="Result" />
  </p>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="overview"></a>
<h2 align="center">Overview</h2>

<div align="center">

Reading a file "line by line" sounds trivial until the constraint kicks in: `read` doesn't
know where lines end, and it can only pull a fixed-size chunk of bytes at a time. `get_next_line`
has to keep whatever it read past the last newline in memory between calls, so the next call
picks up exactly where the previous one left off. That's what makes a `static` variable the
whole point of the exercise rather than a shortcut.

The bonus part pushes that further: a single `get_next_line` able to track multiple file
descriptors at once, each with its own leftover buffer, without losing its place in any of them.

**[Read the full subject](.assets/gnl.en.pdf)**

</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="highlights"></a>
<h2 align="center">Highlights</h2>

Mandatory part plus the multi-descriptor bonus, both implemented.

- **One `static` buffer carries state between calls.** Whatever `read` pulls in past the last newline is kept until the next call, instead of re-reading the file from the start every time.
- **The buffer size is a compile-time flag, not a constant.** `BUFFER_SIZE` is set with `-D` at compile time, and the function has to behave correctly whether it's `1`, `42`, or `9999`.
- **The bonus tracks up to 1024 file descriptors independently.** A `static` array of buffers, one slot per `fd`, lets the function interleave reads from several files without mixing up their leftover data.
- **No `libft`, no `lseek`, no global variables.** The subject explicitly forbids all three; every helper function needed (`ft_strlen`, `ft_strdup`, `ft_strjoin`) is reimplemented locally in `get_next_line_utils.c`.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="build--usage"></a>
<h2 align="center">Build & Usage</h2>

No `Makefile` for this project: the subject compiles it directly with a `BUFFER_SIZE` flag.

```bash
# Mandatory part
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c

# Bonus part (multiple file descriptors)
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c
```

To use it in another project:

```c
#include "get_next_line.h"
```

```bash
cc -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o program
```

<img src=".assets/divider.png" width="100%" alt="" />

<a name="design-notes"></a>
<h2 align="center">Design Notes</h2>

The subject's constraints on `get_next_line` are less about the happy path and more about what
happens at the edges: tiny buffers, huge buffers, and multiple descriptors read out of order.

> [!NOTE]
> **`BUFFER_SIZE` is unknown at write time.** The Moulinette recompiles with different values, including extreme ones like `1` or `9999999`; the read loop has to keep calling `read` and appending to the buffer regardless of how small or large each chunk is.

> [!IMPORTANT]
> **The returned line keeps its trailing `\n`.** Only the very last line of a file that doesn't end with a newline is returned without one; every other line includes it, matching the subject's requirement exactly.

> [!TIP]
> **The bonus reuses the exact same logic per file descriptor.** `get_next_line_bonus` is the mandatory version with one line changed: the single `static char *buffer` becomes `static char *buffer[MAX_FD]`, indexed by `fd`, so each descriptor keeps its own leftover state.

> [!WARNING]
> **`libft`, `lseek`, and global variables are all forbidden here.** Unlike most other projects in this cursus, `get_next_line` can't reuse the `libft` string helpers; `ft_strlen`, `ft_strdup`, and `ft_strjoin` had to be rewritten locally instead.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="project-structure"></a>
<h2 align="center">Project Structure</h2>

```text
GNL/
├── get_next_line.h            # Mandatory header: prototype + BUFFER_SIZE default
├── get_next_line.c            # Mandatory implementation, single static buffer
├── get_next_line_utils.c      # ft_strlen / ft_strdup / ft_strjoin / found_newline
├── get_next_line_bonus.h      # Bonus header: adds MAX_FD
├── get_next_line_bonus.c      # Bonus implementation, static buffer[MAX_FD]
├── get_next_line_utils_bonus.c # Same helpers, compiled for the bonus build
└── .assets/                   # Subject PDF, banner, grade screenshot
```

<img src=".assets/divider.png" width="100%" alt="" />

<a name="function-reference"></a>
<h2 align="center">Function Reference</h2>

<table width="100%">
<tr><th width="24%">Function</th><th>Purpose<img src=".assets/spacer.png" width="900" height="1" alt="" /></th></tr>
<tr><td colspan="2" align="right"><img src=".assets/badges/core.png" height="22" alt="Core (Mandatory)" /></td></tr>
<tr><td align="center"><a href="get_next_line.c"><code>get_next_line</code></a></td><td>Reads and returns the next line from a single file descriptor</td></tr>
<tr><td align="center"><a href="get_next_line.c"><code>read_to_buffer</code></a></td><td>Appends one more chunk of <code>read</code> output to the static buffer</td></tr>
<tr><td align="center"><a href="get_next_line.c"><code>extract_line</code></a></td><td>Splits the buffer into the line to return and the leftover to keep</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/multi-fd.png" height="22" alt="Multi-FD (Bonus)" /></td></tr>
<tr><td align="center"><a href="get_next_line_bonus.c"><code>get_next_line</code></a></td><td>Same logic, indexed by <code>fd</code> across up to <code>MAX_FD</code> descriptors</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/helpers.png" height="22" alt="String Helpers" /></td></tr>
<tr><td align="center"><a href="get_next_line_utils.c"><code>found_newline</code></a></td><td>Returns the index of the first <code>\n</code> in the buffer, or <code>-1</code></td></tr>
<tr><td align="center"><a href="get_next_line_utils.c"><code>ft_strlen</code></a></td><td>String length, <code>NULL</code>-safe</td></tr>
<tr><td align="center"><a href="get_next_line_utils.c"><code>ft_strdup</code></a></td><td>Heap-allocated duplicate of a string</td></tr>
<tr><td align="center"><a href="get_next_line_utils.c"><code>ft_strjoin</code></a></td><td>Concatenates two strings into a new allocation</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="skills-developed"></a>
<h2 align="center">Skills Developed</h2>

<table width="100%">
<tr><th>Learning Outcome<img src=".assets/spacer.png" width="900" height="1" alt="" /></th><th width="28%">Piscine Skill Area</th></tr>
<tr><td>Static variables and state persisting across function calls</td><td align="center">Algorithms & AI</td></tr>
<tr><td>Reading file descriptors through fixed-size buffered reads</td><td align="center">Unix</td></tr>
<tr><td>Manual memory management without leaking on any code path</td><td align="center">Imperative Programming</td></tr>
<tr><td>Designing for edge cases dictated by an external grader</td><td align="center">Rigor</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="result"></a>
<h2 align="center">Result</h2>

<div align="center">
  <img src=".assets/112.png" alt="get_next_line grade" width="220px" />
  <br/>
  <sup><i>Validated on October 28, 2024, ~40 hours</i></sup>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<div align="center">

<sub>42 Lausanne · Common Core</sub>

</div>
