# sandbox_telemetry_parse — 2026-12-10 20:16:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3866194 lines=8560
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8542 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8542} |
| `chromeGpuPssKb` | {'int': 8542} |
| `chromeOtherPssKb` | {'int': 8542} |
| `chromeProcesses` | {'int': 8542} |
| `chromeProfiles` | {'int': 8542} |
| `chromeRendererMaxPssKb` | {'int': 8542} |
| `chromeRendererPssKb` | {'int': 8542} |
| `chromeRenderers` | {'int': 8542} |
| `chromeTabs` | {'int': 8542} |
| `chromeTabsProbedProfiles` | {'int': 8542} |
| `chromeUtilityPssKb` | {'int': 8542} |
| `desktopPssKb` | {'int': 8542} |
| `hostPssKb` | {'int': 8542} |
| `kind` | {'str': 8542} |
| `memAvailableKb` | {'int': 8542} |
| `memTotalKb` | {'int': 8542} |
| `otherPssKb` | {'int': 8542} |
| `processes` | {'int': 8542} |
| `pssFallbackProcesses` | {'int': 8542} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
