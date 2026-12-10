# sandbox_telemetry_parse — 2026-12-10 06:35:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3586152 lines=7940
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7924 |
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
| `chromeBrowserPssKb` | {'int': 7924} |
| `chromeGpuPssKb` | {'int': 7924} |
| `chromeOtherPssKb` | {'int': 7924} |
| `chromeProcesses` | {'int': 7924} |
| `chromeProfiles` | {'int': 7924} |
| `chromeRendererMaxPssKb` | {'int': 7924} |
| `chromeRendererPssKb` | {'int': 7924} |
| `chromeRenderers` | {'int': 7924} |
| `chromeTabs` | {'int': 7924} |
| `chromeTabsProbedProfiles` | {'int': 7924} |
| `chromeUtilityPssKb` | {'int': 7924} |
| `desktopPssKb` | {'int': 7924} |
| `hostPssKb` | {'int': 7924} |
| `kind` | {'str': 7924} |
| `memAvailableKb` | {'int': 7924} |
| `memTotalKb` | {'int': 7924} |
| `otherPssKb` | {'int': 7924} |
| `processes` | {'int': 7924} |
| `pssFallbackProcesses` | {'int': 7924} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
