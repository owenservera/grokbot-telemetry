# sandbox_telemetry_parse — 2026-12-10 22:10:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3905145 lines=8646
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8628 |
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
| `chromeBrowserPssKb` | {'int': 8628} |
| `chromeGpuPssKb` | {'int': 8628} |
| `chromeOtherPssKb` | {'int': 8628} |
| `chromeProcesses` | {'int': 8628} |
| `chromeProfiles` | {'int': 8628} |
| `chromeRendererMaxPssKb` | {'int': 8628} |
| `chromeRendererPssKb` | {'int': 8628} |
| `chromeRenderers` | {'int': 8628} |
| `chromeTabs` | {'int': 8628} |
| `chromeTabsProbedProfiles` | {'int': 8628} |
| `chromeUtilityPssKb` | {'int': 8628} |
| `desktopPssKb` | {'int': 8628} |
| `hostPssKb` | {'int': 8628} |
| `kind` | {'str': 8628} |
| `memAvailableKb` | {'int': 8628} |
| `memTotalKb` | {'int': 8628} |
| `otherPssKb` | {'int': 8628} |
| `processes` | {'int': 8628} |
| `pssFallbackProcesses` | {'int': 8628} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
