# sandbox_telemetry_parse — 2026-11-29 14:34:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1431315 lines=3170
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3162 |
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
| `chromeBrowserPssKb` | {'int': 3162} |
| `chromeGpuPssKb` | {'int': 3162} |
| `chromeOtherPssKb` | {'int': 3162} |
| `chromeProcesses` | {'int': 3162} |
| `chromeProfiles` | {'int': 3162} |
| `chromeRendererMaxPssKb` | {'int': 3162} |
| `chromeRendererPssKb` | {'int': 3162} |
| `chromeRenderers` | {'int': 3162} |
| `chromeTabs` | {'int': 3162} |
| `chromeTabsProbedProfiles` | {'int': 3162} |
| `chromeUtilityPssKb` | {'int': 3162} |
| `desktopPssKb` | {'int': 3162} |
| `hostPssKb` | {'int': 3162} |
| `kind` | {'str': 3162} |
| `memAvailableKb` | {'int': 3162} |
| `memTotalKb` | {'int': 3162} |
| `otherPssKb` | {'int': 3162} |
| `processes` | {'int': 3162} |
| `pssFallbackProcesses` | {'int': 3162} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
