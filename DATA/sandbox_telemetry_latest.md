# sandbox_telemetry_parse — 2026-11-30 03:31:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1684324 lines=3729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3721 |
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
| `chromeBrowserPssKb` | {'int': 3721} |
| `chromeGpuPssKb` | {'int': 3721} |
| `chromeOtherPssKb` | {'int': 3721} |
| `chromeProcesses` | {'int': 3721} |
| `chromeProfiles` | {'int': 3721} |
| `chromeRendererMaxPssKb` | {'int': 3721} |
| `chromeRendererPssKb` | {'int': 3721} |
| `chromeRenderers` | {'int': 3721} |
| `chromeTabs` | {'int': 3721} |
| `chromeTabsProbedProfiles` | {'int': 3721} |
| `chromeUtilityPssKb` | {'int': 3721} |
| `desktopPssKb` | {'int': 3721} |
| `hostPssKb` | {'int': 3721} |
| `kind` | {'str': 3721} |
| `memAvailableKb` | {'int': 3721} |
| `memTotalKb` | {'int': 3721} |
| `otherPssKb` | {'int': 3721} |
| `processes` | {'int': 3721} |
| `pssFallbackProcesses` | {'int': 3721} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
