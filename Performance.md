# Performance Comparison

This page presents a basic performance comparison between `core-shell` and other common Unix shells.

> ⚠️ These benchmarks are informal and intended for general comparison only.  
>
> Performance MAY and SHOULD variate depending on infinite factors. 
>
> Tested on: Arch, Ryzen 5, NVME SSD, Rust 1.86 (release build)
>

---

## Methodology

We used `hyperfine` to benchmark the following tasks:

- **Startup time**: how fast the shell starts and exits.
- **Simple commands execution**: e.g. `echo hi`, `ls -la`

Command used:

```sh
hyperfine -w 3 '<shell> -c "<commands>"'
```

All tests were done with:
- `core-shell` (built in release mode)
- `dash`
- `bash`
- `zsh`
- `fish`

---

## Results

| Shell           | Startup (`-c "exit"`)  | `echo hi` |  `ls -la`   |
|-----------------|------------------------|-----------|-------------|
| **core-shell**  | 0.492 ms               | 0.497 ms  |  0.895 ms   |
| `dash`          | 0.412 ms               | 0.426 ms  |  0.791 ms   |
| `bash`          | 0.643 ms               | 0.644 ms  |  1.109 ms   |
| `zsh`           | 0.756 ms               | 0.761 ms  |  1.221 ms   |
| `fish`          | 91.9 ms                | 92.3 ms   |  93.936 ms  |

---

## Observations

- **Core-shell** outperforms all shells except `dash` in both startup and echo execution time. 
- It is consistently **+40% faster** than `bash` and `zsh` in terms of startup time
- The startup time for `core-shell` is on par with `dash`, making it a strong candidate for `/bin/sh`, Additionally, core-shell is more **modern, memory-safe**, and comes with a wider range of features, making it a compelling choice for more robust and secure scripting environments.
- Compared to interactive shells like `bash`, `zsh`, and `fish`, **core-shell** is **significantly faster**, making it a viable choice for systems requiring speed and low overhead, like embed systems or conteiners.
- **Core-shell** is much faster then `fish` across the 2 tests, **taking 195x less time** (!) for startup and echo operations.

---

## Conclusion

`core-shell` offers excellent performance with extremely fast startup times and minimal overhead, making it ideal for environments that require efficiency and responsiveness. It is especially competitive when compared to traditional shells like `bash`, `zsh`, and `fish`. For systems with limited resources, or those that require ultra-fast execution, `core-shell` stands out as a fast and lightweight alternative without sacrificing usability.
