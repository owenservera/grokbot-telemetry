# sandbox_telemetry_parse — 2026-12-08 07:43:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2654342 lines=5877
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5865 |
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
| `chromeBrowserPssKb` | {'int': 5865} |
| `chromeGpuPssKb` | {'int': 5865} |
| `chromeOtherPssKb` | {'int': 5865} |
| `chromeProcesses` | {'int': 5865} |
| `chromeProfiles` | {'int': 5865} |
| `chromeRendererMaxPssKb` | {'int': 5865} |
| `chromeRendererPssKb` | {'int': 5865} |
| `chromeRenderers` | {'int': 5865} |
| `chromeTabs` | {'int': 5865} |
| `chromeTabsProbedProfiles` | {'int': 5865} |
| `chromeUtilityPssKb` | {'int': 5865} |
| `desktopPssKb` | {'int': 5865} |
| `hostPssKb` | {'int': 5865} |
| `kind` | {'str': 5865} |
| `memAvailableKb` | {'int': 5865} |
| `memTotalKb` | {'int': 5865} |
| `otherPssKb` | {'int': 5865} |
| `processes` | {'int': 5865} |
| `pssFallbackProcesses` | {'int': 5865} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
