# sandbox_telemetry_parse — 2026-11-29 06:03:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1249916 lines=2769
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2761 |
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
| `chromeBrowserPssKb` | {'int': 2761} |
| `chromeGpuPssKb` | {'int': 2761} |
| `chromeOtherPssKb` | {'int': 2761} |
| `chromeProcesses` | {'int': 2761} |
| `chromeProfiles` | {'int': 2761} |
| `chromeRendererMaxPssKb` | {'int': 2761} |
| `chromeRendererPssKb` | {'int': 2761} |
| `chromeRenderers` | {'int': 2761} |
| `chromeTabs` | {'int': 2761} |
| `chromeTabsProbedProfiles` | {'int': 2761} |
| `chromeUtilityPssKb` | {'int': 2761} |
| `desktopPssKb` | {'int': 2761} |
| `hostPssKb` | {'int': 2761} |
| `kind` | {'str': 2761} |
| `memAvailableKb` | {'int': 2761} |
| `memTotalKb` | {'int': 2761} |
| `otherPssKb` | {'int': 2761} |
| `processes` | {'int': 2761} |
| `pssFallbackProcesses` | {'int': 2761} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
