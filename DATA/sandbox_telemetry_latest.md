# sandbox_telemetry_parse — 2026-12-10 11:40:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3690775 lines=8171
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8155 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8155} |
| `chromeGpuPssKb` | {'int': 8155} |
| `chromeOtherPssKb` | {'int': 8155} |
| `chromeProcesses` | {'int': 8155} |
| `chromeProfiles` | {'int': 8155} |
| `chromeRendererMaxPssKb` | {'int': 8155} |
| `chromeRendererPssKb` | {'int': 8155} |
| `chromeRenderers` | {'int': 8155} |
| `chromeTabs` | {'int': 8155} |
| `chromeTabsProbedProfiles` | {'int': 8155} |
| `chromeUtilityPssKb` | {'int': 8155} |
| `desktopPssKb` | {'int': 8155} |
| `hostPssKb` | {'int': 8155} |
| `kind` | {'str': 8155} |
| `memAvailableKb` | {'int': 8155} |
| `memTotalKb` | {'int': 8155} |
| `otherPssKb` | {'int': 8155} |
| `processes` | {'int': 8155} |
| `pssFallbackProcesses` | {'int': 8155} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
