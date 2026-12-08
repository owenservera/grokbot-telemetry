# sandbox_telemetry_parse — 2026-12-08 05:44:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2613195 lines=5786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5774 |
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
| `chromeBrowserPssKb` | {'int': 5774} |
| `chromeGpuPssKb` | {'int': 5774} |
| `chromeOtherPssKb` | {'int': 5774} |
| `chromeProcesses` | {'int': 5774} |
| `chromeProfiles` | {'int': 5774} |
| `chromeRendererMaxPssKb` | {'int': 5774} |
| `chromeRendererPssKb` | {'int': 5774} |
| `chromeRenderers` | {'int': 5774} |
| `chromeTabs` | {'int': 5774} |
| `chromeTabsProbedProfiles` | {'int': 5774} |
| `chromeUtilityPssKb` | {'int': 5774} |
| `desktopPssKb` | {'int': 5774} |
| `hostPssKb` | {'int': 5774} |
| `kind` | {'str': 5774} |
| `memAvailableKb` | {'int': 5774} |
| `memTotalKb` | {'int': 5774} |
| `otherPssKb` | {'int': 5774} |
| `processes` | {'int': 5774} |
| `pssFallbackProcesses` | {'int': 5774} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
