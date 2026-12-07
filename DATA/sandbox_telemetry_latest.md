# sandbox_telemetry_parse — 2026-12-07 22:45:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2455631 lines=5438
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5426 |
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
| `chromeBrowserPssKb` | {'int': 5426} |
| `chromeGpuPssKb` | {'int': 5426} |
| `chromeOtherPssKb` | {'int': 5426} |
| `chromeProcesses` | {'int': 5426} |
| `chromeProfiles` | {'int': 5426} |
| `chromeRendererMaxPssKb` | {'int': 5426} |
| `chromeRendererPssKb` | {'int': 5426} |
| `chromeRenderers` | {'int': 5426} |
| `chromeTabs` | {'int': 5426} |
| `chromeTabsProbedProfiles` | {'int': 5426} |
| `chromeUtilityPssKb` | {'int': 5426} |
| `desktopPssKb` | {'int': 5426} |
| `hostPssKb` | {'int': 5426} |
| `kind` | {'str': 5426} |
| `memAvailableKb` | {'int': 5426} |
| `memTotalKb` | {'int': 5426} |
| `otherPssKb` | {'int': 5426} |
| `processes` | {'int': 5426} |
| `pssFallbackProcesses` | {'int': 5426} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
