# sandbox_telemetry_parse — 2026-12-01 18:34:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2426727 lines=5372
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5362 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5362} |
| `chromeGpuPssKb` | {'int': 5362} |
| `chromeOtherPssKb` | {'int': 5362} |
| `chromeProcesses` | {'int': 5362} |
| `chromeProfiles` | {'int': 5362} |
| `chromeRendererMaxPssKb` | {'int': 5362} |
| `chromeRendererPssKb` | {'int': 5362} |
| `chromeRenderers` | {'int': 5362} |
| `chromeTabs` | {'int': 5362} |
| `chromeTabsProbedProfiles` | {'int': 5362} |
| `chromeUtilityPssKb` | {'int': 5362} |
| `desktopPssKb` | {'int': 5362} |
| `hostPssKb` | {'int': 5362} |
| `kind` | {'str': 5362} |
| `memAvailableKb` | {'int': 5362} |
| `memTotalKb` | {'int': 5362} |
| `otherPssKb` | {'int': 5362} |
| `processes` | {'int': 5362} |
| `pssFallbackProcesses` | {'int': 5362} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
