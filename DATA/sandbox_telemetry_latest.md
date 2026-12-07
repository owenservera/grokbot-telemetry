# sandbox_telemetry_parse — 2026-12-07 07:51:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2149461 lines=4762
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4750 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4750} |
| `chromeGpuPssKb` | {'int': 4750} |
| `chromeOtherPssKb` | {'int': 4750} |
| `chromeProcesses` | {'int': 4750} |
| `chromeProfiles` | {'int': 4750} |
| `chromeRendererMaxPssKb` | {'int': 4750} |
| `chromeRendererPssKb` | {'int': 4750} |
| `chromeRenderers` | {'int': 4750} |
| `chromeTabs` | {'int': 4750} |
| `chromeTabsProbedProfiles` | {'int': 4750} |
| `chromeUtilityPssKb` | {'int': 4750} |
| `desktopPssKb` | {'int': 4750} |
| `hostPssKb` | {'int': 4750} |
| `kind` | {'str': 4750} |
| `memAvailableKb` | {'int': 4750} |
| `memTotalKb` | {'int': 4750} |
| `otherPssKb` | {'int': 4750} |
| `processes` | {'int': 4750} |
| `pssFallbackProcesses` | {'int': 4750} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
