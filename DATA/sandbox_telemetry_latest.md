# sandbox_telemetry_parse — 2026-12-05 08:38:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1253237 lines=2781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2769 |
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
| `chromeBrowserPssKb` | {'int': 2769} |
| `chromeGpuPssKb` | {'int': 2769} |
| `chromeOtherPssKb` | {'int': 2769} |
| `chromeProcesses` | {'int': 2769} |
| `chromeProfiles` | {'int': 2769} |
| `chromeRendererMaxPssKb` | {'int': 2769} |
| `chromeRendererPssKb` | {'int': 2769} |
| `chromeRenderers` | {'int': 2769} |
| `chromeTabs` | {'int': 2769} |
| `chromeTabsProbedProfiles` | {'int': 2769} |
| `chromeUtilityPssKb` | {'int': 2769} |
| `desktopPssKb` | {'int': 2769} |
| `hostPssKb` | {'int': 2769} |
| `kind` | {'str': 2769} |
| `memAvailableKb` | {'int': 2769} |
| `memTotalKb` | {'int': 2769} |
| `otherPssKb` | {'int': 2769} |
| `processes` | {'int': 2769} |
| `pssFallbackProcesses` | {'int': 2769} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
