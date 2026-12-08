# sandbox_telemetry_parse — 2026-12-08 12:13:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2748449 lines=6085
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6073 |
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
| `chromeBrowserPssKb` | {'int': 6073} |
| `chromeGpuPssKb` | {'int': 6073} |
| `chromeOtherPssKb` | {'int': 6073} |
| `chromeProcesses` | {'int': 6073} |
| `chromeProfiles` | {'int': 6073} |
| `chromeRendererMaxPssKb` | {'int': 6073} |
| `chromeRendererPssKb` | {'int': 6073} |
| `chromeRenderers` | {'int': 6073} |
| `chromeTabs` | {'int': 6073} |
| `chromeTabsProbedProfiles` | {'int': 6073} |
| `chromeUtilityPssKb` | {'int': 6073} |
| `desktopPssKb` | {'int': 6073} |
| `hostPssKb` | {'int': 6073} |
| `kind` | {'str': 6073} |
| `memAvailableKb` | {'int': 6073} |
| `memTotalKb` | {'int': 6073} |
| `otherPssKb` | {'int': 6073} |
| `processes` | {'int': 6073} |
| `pssFallbackProcesses` | {'int': 6073} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
