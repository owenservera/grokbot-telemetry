# sandbox_telemetry_parse — 2026-11-30 20:28:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2019125 lines=4469
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4461 |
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
| `chromeBrowserPssKb` | {'int': 4461} |
| `chromeGpuPssKb` | {'int': 4461} |
| `chromeOtherPssKb` | {'int': 4461} |
| `chromeProcesses` | {'int': 4461} |
| `chromeProfiles` | {'int': 4461} |
| `chromeRendererMaxPssKb` | {'int': 4461} |
| `chromeRendererPssKb` | {'int': 4461} |
| `chromeRenderers` | {'int': 4461} |
| `chromeTabs` | {'int': 4461} |
| `chromeTabsProbedProfiles` | {'int': 4461} |
| `chromeUtilityPssKb` | {'int': 4461} |
| `desktopPssKb` | {'int': 4461} |
| `hostPssKb` | {'int': 4461} |
| `kind` | {'str': 4461} |
| `memAvailableKb` | {'int': 4461} |
| `memTotalKb` | {'int': 4461} |
| `otherPssKb` | {'int': 4461} |
| `processes` | {'int': 4461} |
| `pssFallbackProcesses` | {'int': 4461} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
