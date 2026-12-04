# sandbox_telemetry_parse — 2026-12-04 11:48:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=867067 lines=1927
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1915 |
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
| `chromeBrowserPssKb` | {'int': 1915} |
| `chromeGpuPssKb` | {'int': 1915} |
| `chromeOtherPssKb` | {'int': 1915} |
| `chromeProcesses` | {'int': 1915} |
| `chromeProfiles` | {'int': 1915} |
| `chromeRendererMaxPssKb` | {'int': 1915} |
| `chromeRendererPssKb` | {'int': 1915} |
| `chromeRenderers` | {'int': 1915} |
| `chromeTabs` | {'int': 1915} |
| `chromeTabsProbedProfiles` | {'int': 1915} |
| `chromeUtilityPssKb` | {'int': 1915} |
| `desktopPssKb` | {'int': 1915} |
| `hostPssKb` | {'int': 1915} |
| `kind` | {'str': 1915} |
| `memAvailableKb` | {'int': 1915} |
| `memTotalKb` | {'int': 1915} |
| `otherPssKb` | {'int': 1915} |
| `processes` | {'int': 1915} |
| `pssFallbackProcesses` | {'int': 1915} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
