# sandbox_telemetry_parse — 2026-12-06 17:30:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1864747 lines=4133
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4121 |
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
| `chromeBrowserPssKb` | {'int': 4121} |
| `chromeGpuPssKb` | {'int': 4121} |
| `chromeOtherPssKb` | {'int': 4121} |
| `chromeProcesses` | {'int': 4121} |
| `chromeProfiles` | {'int': 4121} |
| `chromeRendererMaxPssKb` | {'int': 4121} |
| `chromeRendererPssKb` | {'int': 4121} |
| `chromeRenderers` | {'int': 4121} |
| `chromeTabs` | {'int': 4121} |
| `chromeTabsProbedProfiles` | {'int': 4121} |
| `chromeUtilityPssKb` | {'int': 4121} |
| `desktopPssKb` | {'int': 4121} |
| `hostPssKb` | {'int': 4121} |
| `kind` | {'str': 4121} |
| `memAvailableKb` | {'int': 4121} |
| `memTotalKb` | {'int': 4121} |
| `otherPssKb` | {'int': 4121} |
| `processes` | {'int': 4121} |
| `pssFallbackProcesses` | {'int': 4121} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
