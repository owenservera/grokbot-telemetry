# sandbox_telemetry_parse — 2026-11-29 12:52:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1396480 lines=3093
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3085 |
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
| `chromeBrowserPssKb` | {'int': 3085} |
| `chromeGpuPssKb` | {'int': 3085} |
| `chromeOtherPssKb` | {'int': 3085} |
| `chromeProcesses` | {'int': 3085} |
| `chromeProfiles` | {'int': 3085} |
| `chromeRendererMaxPssKb` | {'int': 3085} |
| `chromeRendererPssKb` | {'int': 3085} |
| `chromeRenderers` | {'int': 3085} |
| `chromeTabs` | {'int': 3085} |
| `chromeTabsProbedProfiles` | {'int': 3085} |
| `chromeUtilityPssKb` | {'int': 3085} |
| `desktopPssKb` | {'int': 3085} |
| `hostPssKb` | {'int': 3085} |
| `kind` | {'str': 3085} |
| `memAvailableKb` | {'int': 3085} |
| `memTotalKb` | {'int': 3085} |
| `otherPssKb` | {'int': 3085} |
| `processes` | {'int': 3085} |
| `pssFallbackProcesses` | {'int': 3085} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
