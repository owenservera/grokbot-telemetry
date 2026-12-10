# sandbox_telemetry_parse — 2026-12-10 22:25:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3910579 lines=8658
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8640 |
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
| `chromeBrowserPssKb` | {'int': 8640} |
| `chromeGpuPssKb` | {'int': 8640} |
| `chromeOtherPssKb` | {'int': 8640} |
| `chromeProcesses` | {'int': 8640} |
| `chromeProfiles` | {'int': 8640} |
| `chromeRendererMaxPssKb` | {'int': 8640} |
| `chromeRendererPssKb` | {'int': 8640} |
| `chromeRenderers` | {'int': 8640} |
| `chromeTabs` | {'int': 8640} |
| `chromeTabsProbedProfiles` | {'int': 8640} |
| `chromeUtilityPssKb` | {'int': 8640} |
| `desktopPssKb` | {'int': 8640} |
| `hostPssKb` | {'int': 8640} |
| `kind` | {'str': 8640} |
| `memAvailableKb` | {'int': 8640} |
| `memTotalKb` | {'int': 8640} |
| `otherPssKb` | {'int': 8640} |
| `processes` | {'int': 8640} |
| `pssFallbackProcesses` | {'int': 8640} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
