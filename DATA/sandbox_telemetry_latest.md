# sandbox_telemetry_parse — 2026-11-30 07:03:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1751254 lines=3877
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3869 |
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
| `chromeBrowserPssKb` | {'int': 3869} |
| `chromeGpuPssKb` | {'int': 3869} |
| `chromeOtherPssKb` | {'int': 3869} |
| `chromeProcesses` | {'int': 3869} |
| `chromeProfiles` | {'int': 3869} |
| `chromeRendererMaxPssKb` | {'int': 3869} |
| `chromeRendererPssKb` | {'int': 3869} |
| `chromeRenderers` | {'int': 3869} |
| `chromeTabs` | {'int': 3869} |
| `chromeTabsProbedProfiles` | {'int': 3869} |
| `chromeUtilityPssKb` | {'int': 3869} |
| `desktopPssKb` | {'int': 3869} |
| `hostPssKb` | {'int': 3869} |
| `kind` | {'str': 3869} |
| `memAvailableKb` | {'int': 3869} |
| `memTotalKb` | {'int': 3869} |
| `otherPssKb` | {'int': 3869} |
| `processes` | {'int': 3869} |
| `pssFallbackProcesses` | {'int': 3869} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
