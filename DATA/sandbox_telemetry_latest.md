# sandbox_telemetry_parse — 2026-12-10 12:07:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3701193 lines=8194
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8178 |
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
| `chromeBrowserPssKb` | {'int': 8178} |
| `chromeGpuPssKb` | {'int': 8178} |
| `chromeOtherPssKb` | {'int': 8178} |
| `chromeProcesses` | {'int': 8178} |
| `chromeProfiles` | {'int': 8178} |
| `chromeRendererMaxPssKb` | {'int': 8178} |
| `chromeRendererPssKb` | {'int': 8178} |
| `chromeRenderers` | {'int': 8178} |
| `chromeTabs` | {'int': 8178} |
| `chromeTabsProbedProfiles` | {'int': 8178} |
| `chromeUtilityPssKb` | {'int': 8178} |
| `desktopPssKb` | {'int': 8178} |
| `hostPssKb` | {'int': 8178} |
| `kind` | {'str': 8178} |
| `memAvailableKb` | {'int': 8178} |
| `memTotalKb` | {'int': 8178} |
| `otherPssKb` | {'int': 8178} |
| `processes` | {'int': 8178} |
| `pssFallbackProcesses` | {'int': 8178} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
