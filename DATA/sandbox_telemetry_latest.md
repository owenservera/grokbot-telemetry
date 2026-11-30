# sandbox_telemetry_parse — 2026-11-30 01:03:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1639550 lines=3630
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3622 |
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
| `chromeBrowserPssKb` | {'int': 3622} |
| `chromeGpuPssKb` | {'int': 3622} |
| `chromeOtherPssKb` | {'int': 3622} |
| `chromeProcesses` | {'int': 3622} |
| `chromeProfiles` | {'int': 3622} |
| `chromeRendererMaxPssKb` | {'int': 3622} |
| `chromeRendererPssKb` | {'int': 3622} |
| `chromeRenderers` | {'int': 3622} |
| `chromeTabs` | {'int': 3622} |
| `chromeTabsProbedProfiles` | {'int': 3622} |
| `chromeUtilityPssKb` | {'int': 3622} |
| `desktopPssKb` | {'int': 3622} |
| `hostPssKb` | {'int': 3622} |
| `kind` | {'str': 3622} |
| `memAvailableKb` | {'int': 3622} |
| `memTotalKb` | {'int': 3622} |
| `otherPssKb` | {'int': 3622} |
| `processes` | {'int': 3622} |
| `pssFallbackProcesses` | {'int': 3622} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
