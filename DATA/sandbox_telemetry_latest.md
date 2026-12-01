# sandbox_telemetry_parse — 2026-12-01 07:40:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2221695 lines=4917
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4909 |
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
| `chromeBrowserPssKb` | {'int': 4909} |
| `chromeGpuPssKb` | {'int': 4909} |
| `chromeOtherPssKb` | {'int': 4909} |
| `chromeProcesses` | {'int': 4909} |
| `chromeProfiles` | {'int': 4909} |
| `chromeRendererMaxPssKb` | {'int': 4909} |
| `chromeRendererPssKb` | {'int': 4909} |
| `chromeRenderers` | {'int': 4909} |
| `chromeTabs` | {'int': 4909} |
| `chromeTabsProbedProfiles` | {'int': 4909} |
| `chromeUtilityPssKb` | {'int': 4909} |
| `desktopPssKb` | {'int': 4909} |
| `hostPssKb` | {'int': 4909} |
| `kind` | {'str': 4909} |
| `memAvailableKb` | {'int': 4909} |
| `memTotalKb` | {'int': 4909} |
| `otherPssKb` | {'int': 4909} |
| `processes` | {'int': 4909} |
| `pssFallbackProcesses` | {'int': 4909} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
