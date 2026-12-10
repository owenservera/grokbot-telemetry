# sandbox_telemetry_parse — 2026-12-10 03:00:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3507457 lines=7766
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7750 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7750} |
| `chromeGpuPssKb` | {'int': 7750} |
| `chromeOtherPssKb` | {'int': 7750} |
| `chromeProcesses` | {'int': 7750} |
| `chromeProfiles` | {'int': 7750} |
| `chromeRendererMaxPssKb` | {'int': 7750} |
| `chromeRendererPssKb` | {'int': 7750} |
| `chromeRenderers` | {'int': 7750} |
| `chromeTabs` | {'int': 7750} |
| `chromeTabsProbedProfiles` | {'int': 7750} |
| `chromeUtilityPssKb` | {'int': 7750} |
| `desktopPssKb` | {'int': 7750} |
| `hostPssKb` | {'int': 7750} |
| `kind` | {'str': 7750} |
| `memAvailableKb` | {'int': 7750} |
| `memTotalKb` | {'int': 7750} |
| `otherPssKb` | {'int': 7750} |
| `processes` | {'int': 7750} |
| `pssFallbackProcesses` | {'int': 7750} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
