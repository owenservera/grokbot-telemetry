# sandbox_telemetry_parse — 2026-12-11 00:58:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3960401 lines=8768
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8750 |
| `egress_tunnel` | 13 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8750} |
| `chromeGpuPssKb` | {'int': 8750} |
| `chromeOtherPssKb` | {'int': 8750} |
| `chromeProcesses` | {'int': 8750} |
| `chromeProfiles` | {'int': 8750} |
| `chromeRendererMaxPssKb` | {'int': 8750} |
| `chromeRendererPssKb` | {'int': 8750} |
| `chromeRenderers` | {'int': 8750} |
| `chromeTabs` | {'int': 8750} |
| `chromeTabsProbedProfiles` | {'int': 8750} |
| `chromeUtilityPssKb` | {'int': 8750} |
| `desktopPssKb` | {'int': 8750} |
| `hostPssKb` | {'int': 8750} |
| `kind` | {'str': 8750} |
| `memAvailableKb` | {'int': 8750} |
| `memTotalKb` | {'int': 8750} |
| `otherPssKb` | {'int': 8750} |
| `processes` | {'int': 8750} |
| `pssFallbackProcesses` | {'int': 8750} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
