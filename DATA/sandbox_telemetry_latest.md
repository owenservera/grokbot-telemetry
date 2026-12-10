# sandbox_telemetry_parse — 2026-12-10 10:14:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3661786 lines=8107
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8091 |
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
| `chromeBrowserPssKb` | {'int': 8091} |
| `chromeGpuPssKb` | {'int': 8091} |
| `chromeOtherPssKb` | {'int': 8091} |
| `chromeProcesses` | {'int': 8091} |
| `chromeProfiles` | {'int': 8091} |
| `chromeRendererMaxPssKb` | {'int': 8091} |
| `chromeRendererPssKb` | {'int': 8091} |
| `chromeRenderers` | {'int': 8091} |
| `chromeTabs` | {'int': 8091} |
| `chromeTabsProbedProfiles` | {'int': 8091} |
| `chromeUtilityPssKb` | {'int': 8091} |
| `desktopPssKb` | {'int': 8091} |
| `hostPssKb` | {'int': 8091} |
| `kind` | {'str': 8091} |
| `memAvailableKb` | {'int': 8091} |
| `memTotalKb` | {'int': 8091} |
| `otherPssKb` | {'int': 8091} |
| `processes` | {'int': 8091} |
| `pssFallbackProcesses` | {'int': 8091} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
