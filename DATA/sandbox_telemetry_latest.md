# sandbox_telemetry_parse — 2026-12-01 16:11:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2384633 lines=5279
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5269 |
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
| `chromeBrowserPssKb` | {'int': 5269} |
| `chromeGpuPssKb` | {'int': 5269} |
| `chromeOtherPssKb` | {'int': 5269} |
| `chromeProcesses` | {'int': 5269} |
| `chromeProfiles` | {'int': 5269} |
| `chromeRendererMaxPssKb` | {'int': 5269} |
| `chromeRendererPssKb` | {'int': 5269} |
| `chromeRenderers` | {'int': 5269} |
| `chromeTabs` | {'int': 5269} |
| `chromeTabsProbedProfiles` | {'int': 5269} |
| `chromeUtilityPssKb` | {'int': 5269} |
| `desktopPssKb` | {'int': 5269} |
| `hostPssKb` | {'int': 5269} |
| `kind` | {'str': 5269} |
| `memAvailableKb` | {'int': 5269} |
| `memTotalKb` | {'int': 5269} |
| `otherPssKb` | {'int': 5269} |
| `processes` | {'int': 5269} |
| `pssFallbackProcesses` | {'int': 5269} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
