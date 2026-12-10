# sandbox_telemetry_parse — 2026-12-10 18:27:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3827698 lines=8475
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8457 |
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
| `chromeBrowserPssKb` | {'int': 8457} |
| `chromeGpuPssKb` | {'int': 8457} |
| `chromeOtherPssKb` | {'int': 8457} |
| `chromeProcesses` | {'int': 8457} |
| `chromeProfiles` | {'int': 8457} |
| `chromeRendererMaxPssKb` | {'int': 8457} |
| `chromeRendererPssKb` | {'int': 8457} |
| `chromeRenderers` | {'int': 8457} |
| `chromeTabs` | {'int': 8457} |
| `chromeTabsProbedProfiles` | {'int': 8457} |
| `chromeUtilityPssKb` | {'int': 8457} |
| `desktopPssKb` | {'int': 8457} |
| `hostPssKb` | {'int': 8457} |
| `kind` | {'str': 8457} |
| `memAvailableKb` | {'int': 8457} |
| `memTotalKb` | {'int': 8457} |
| `otherPssKb` | {'int': 8457} |
| `processes` | {'int': 8457} |
| `pssFallbackProcesses` | {'int': 8457} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
