# sandbox_telemetry_parse — 2026-12-01 15:52:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2379060 lines=5265
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5257 |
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
| `chromeBrowserPssKb` | {'int': 5257} |
| `chromeGpuPssKb` | {'int': 5257} |
| `chromeOtherPssKb` | {'int': 5257} |
| `chromeProcesses` | {'int': 5257} |
| `chromeProfiles` | {'int': 5257} |
| `chromeRendererMaxPssKb` | {'int': 5257} |
| `chromeRendererPssKb` | {'int': 5257} |
| `chromeRenderers` | {'int': 5257} |
| `chromeTabs` | {'int': 5257} |
| `chromeTabsProbedProfiles` | {'int': 5257} |
| `chromeUtilityPssKb` | {'int': 5257} |
| `desktopPssKb` | {'int': 5257} |
| `hostPssKb` | {'int': 5257} |
| `kind` | {'str': 5257} |
| `memAvailableKb` | {'int': 5257} |
| `memTotalKb` | {'int': 5257} |
| `otherPssKb` | {'int': 5257} |
| `processes` | {'int': 5257} |
| `pssFallbackProcesses` | {'int': 5257} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
