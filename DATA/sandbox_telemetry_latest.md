# sandbox_telemetry_parse — 2026-12-09 01:46:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3011450 lines=6668
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6654 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6654} |
| `chromeGpuPssKb` | {'int': 6654} |
| `chromeOtherPssKb` | {'int': 6654} |
| `chromeProcesses` | {'int': 6654} |
| `chromeProfiles` | {'int': 6654} |
| `chromeRendererMaxPssKb` | {'int': 6654} |
| `chromeRendererPssKb` | {'int': 6654} |
| `chromeRenderers` | {'int': 6654} |
| `chromeTabs` | {'int': 6654} |
| `chromeTabsProbedProfiles` | {'int': 6654} |
| `chromeUtilityPssKb` | {'int': 6654} |
| `desktopPssKb` | {'int': 6654} |
| `hostPssKb` | {'int': 6654} |
| `kind` | {'str': 6654} |
| `memAvailableKb` | {'int': 6654} |
| `memTotalKb` | {'int': 6654} |
| `otherPssKb` | {'int': 6654} |
| `processes` | {'int': 6654} |
| `pssFallbackProcesses` | {'int': 6654} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
