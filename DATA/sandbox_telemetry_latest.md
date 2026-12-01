# sandbox_telemetry_parse — 2026-12-01 14:19:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2350117 lines=5201
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5193 |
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
| `chromeBrowserPssKb` | {'int': 5193} |
| `chromeGpuPssKb` | {'int': 5193} |
| `chromeOtherPssKb` | {'int': 5193} |
| `chromeProcesses` | {'int': 5193} |
| `chromeProfiles` | {'int': 5193} |
| `chromeRendererMaxPssKb` | {'int': 5193} |
| `chromeRendererPssKb` | {'int': 5193} |
| `chromeRenderers` | {'int': 5193} |
| `chromeTabs` | {'int': 5193} |
| `chromeTabsProbedProfiles` | {'int': 5193} |
| `chromeUtilityPssKb` | {'int': 5193} |
| `desktopPssKb` | {'int': 5193} |
| `hostPssKb` | {'int': 5193} |
| `kind` | {'str': 5193} |
| `memAvailableKb` | {'int': 5193} |
| `memTotalKb` | {'int': 5193} |
| `otherPssKb` | {'int': 5193} |
| `processes` | {'int': 5193} |
| `pssFallbackProcesses` | {'int': 5193} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
