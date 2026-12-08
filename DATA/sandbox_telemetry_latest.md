# sandbox_telemetry_parse — 2026-12-08 09:08:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2684201 lines=5943
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5931 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5931} |
| `chromeGpuPssKb` | {'int': 5931} |
| `chromeOtherPssKb` | {'int': 5931} |
| `chromeProcesses` | {'int': 5931} |
| `chromeProfiles` | {'int': 5931} |
| `chromeRendererMaxPssKb` | {'int': 5931} |
| `chromeRendererPssKb` | {'int': 5931} |
| `chromeRenderers` | {'int': 5931} |
| `chromeTabs` | {'int': 5931} |
| `chromeTabsProbedProfiles` | {'int': 5931} |
| `chromeUtilityPssKb` | {'int': 5931} |
| `desktopPssKb` | {'int': 5931} |
| `hostPssKb` | {'int': 5931} |
| `kind` | {'str': 5931} |
| `memAvailableKb` | {'int': 5931} |
| `memTotalKb` | {'int': 5931} |
| `otherPssKb` | {'int': 5931} |
| `processes` | {'int': 5931} |
| `pssFallbackProcesses` | {'int': 5931} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
