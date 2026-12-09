# sandbox_telemetry_parse — 2026-12-09 05:51:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3089678 lines=6841
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6827 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6827} |
| `chromeGpuPssKb` | {'int': 6827} |
| `chromeOtherPssKb` | {'int': 6827} |
| `chromeProcesses` | {'int': 6827} |
| `chromeProfiles` | {'int': 6827} |
| `chromeRendererMaxPssKb` | {'int': 6827} |
| `chromeRendererPssKb` | {'int': 6827} |
| `chromeRenderers` | {'int': 6827} |
| `chromeTabs` | {'int': 6827} |
| `chromeTabsProbedProfiles` | {'int': 6827} |
| `chromeUtilityPssKb` | {'int': 6827} |
| `desktopPssKb` | {'int': 6827} |
| `hostPssKb` | {'int': 6827} |
| `kind` | {'str': 6827} |
| `memAvailableKb` | {'int': 6827} |
| `memTotalKb` | {'int': 6827} |
| `otherPssKb` | {'int': 6827} |
| `processes` | {'int': 6827} |
| `pssFallbackProcesses` | {'int': 6827} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
