# sandbox_telemetry_parse — 2026-11-29 05:52:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1244933 lines=2758
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2750 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 2750} |
| `chromeGpuPssKb` | {'int': 2750} |
| `chromeOtherPssKb` | {'int': 2750} |
| `chromeProcesses` | {'int': 2750} |
| `chromeProfiles` | {'int': 2750} |
| `chromeRendererMaxPssKb` | {'int': 2750} |
| `chromeRendererPssKb` | {'int': 2750} |
| `chromeRenderers` | {'int': 2750} |
| `chromeTabs` | {'int': 2750} |
| `chromeTabsProbedProfiles` | {'int': 2750} |
| `chromeUtilityPssKb` | {'int': 2750} |
| `desktopPssKb` | {'int': 2750} |
| `hostPssKb` | {'int': 2750} |
| `kind` | {'str': 2750} |
| `memAvailableKb` | {'int': 2750} |
| `memTotalKb` | {'int': 2750} |
| `otherPssKb` | {'int': 2750} |
| `processes` | {'int': 2750} |
| `pssFallbackProcesses` | {'int': 2750} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
