# sandbox_telemetry_parse — 2026-11-29 04:01:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1201954 lines=2663
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2655 |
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
| `chromeBrowserPssKb` | {'int': 2655} |
| `chromeGpuPssKb` | {'int': 2655} |
| `chromeOtherPssKb` | {'int': 2655} |
| `chromeProcesses` | {'int': 2655} |
| `chromeProfiles` | {'int': 2655} |
| `chromeRendererMaxPssKb` | {'int': 2655} |
| `chromeRendererPssKb` | {'int': 2655} |
| `chromeRenderers` | {'int': 2655} |
| `chromeTabs` | {'int': 2655} |
| `chromeTabsProbedProfiles` | {'int': 2655} |
| `chromeUtilityPssKb` | {'int': 2655} |
| `desktopPssKb` | {'int': 2655} |
| `hostPssKb` | {'int': 2655} |
| `kind` | {'str': 2655} |
| `memAvailableKb` | {'int': 2655} |
| `memTotalKb` | {'int': 2655} |
| `otherPssKb` | {'int': 2655} |
| `processes` | {'int': 2655} |
| `pssFallbackProcesses` | {'int': 2655} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
