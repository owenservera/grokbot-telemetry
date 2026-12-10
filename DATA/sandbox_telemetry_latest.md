# sandbox_telemetry_parse — 2026-12-10 06:46:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3590228 lines=7949
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7933 |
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
| `chromeBrowserPssKb` | {'int': 7933} |
| `chromeGpuPssKb` | {'int': 7933} |
| `chromeOtherPssKb` | {'int': 7933} |
| `chromeProcesses` | {'int': 7933} |
| `chromeProfiles` | {'int': 7933} |
| `chromeRendererMaxPssKb` | {'int': 7933} |
| `chromeRendererPssKb` | {'int': 7933} |
| `chromeRenderers` | {'int': 7933} |
| `chromeTabs` | {'int': 7933} |
| `chromeTabsProbedProfiles` | {'int': 7933} |
| `chromeUtilityPssKb` | {'int': 7933} |
| `desktopPssKb` | {'int': 7933} |
| `hostPssKb` | {'int': 7933} |
| `kind` | {'str': 7933} |
| `memAvailableKb` | {'int': 7933} |
| `memTotalKb` | {'int': 7933} |
| `otherPssKb` | {'int': 7933} |
| `processes` | {'int': 7933} |
| `pssFallbackProcesses` | {'int': 7933} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
