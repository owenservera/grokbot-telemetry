# sandbox_telemetry_parse — 2026-12-09 21:45:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3404335 lines=7538
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7522 |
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
| `chromeBrowserPssKb` | {'int': 7522} |
| `chromeGpuPssKb` | {'int': 7522} |
| `chromeOtherPssKb` | {'int': 7522} |
| `chromeProcesses` | {'int': 7522} |
| `chromeProfiles` | {'int': 7522} |
| `chromeRendererMaxPssKb` | {'int': 7522} |
| `chromeRendererPssKb` | {'int': 7522} |
| `chromeRenderers` | {'int': 7522} |
| `chromeTabs` | {'int': 7522} |
| `chromeTabsProbedProfiles` | {'int': 7522} |
| `chromeUtilityPssKb` | {'int': 7522} |
| `desktopPssKb` | {'int': 7522} |
| `hostPssKb` | {'int': 7522} |
| `kind` | {'str': 7522} |
| `memAvailableKb` | {'int': 7522} |
| `memTotalKb` | {'int': 7522} |
| `otherPssKb` | {'int': 7522} |
| `processes` | {'int': 7522} |
| `pssFallbackProcesses` | {'int': 7522} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
