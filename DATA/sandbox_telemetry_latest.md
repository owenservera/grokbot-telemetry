# sandbox_telemetry_parse — 2026-12-06 12:56:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1777415 lines=3940
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3928 |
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
| `chromeBrowserPssKb` | {'int': 3928} |
| `chromeGpuPssKb` | {'int': 3928} |
| `chromeOtherPssKb` | {'int': 3928} |
| `chromeProcesses` | {'int': 3928} |
| `chromeProfiles` | {'int': 3928} |
| `chromeRendererMaxPssKb` | {'int': 3928} |
| `chromeRendererPssKb` | {'int': 3928} |
| `chromeRenderers` | {'int': 3928} |
| `chromeTabs` | {'int': 3928} |
| `chromeTabsProbedProfiles` | {'int': 3928} |
| `chromeUtilityPssKb` | {'int': 3928} |
| `desktopPssKb` | {'int': 3928} |
| `hostPssKb` | {'int': 3928} |
| `kind` | {'str': 3928} |
| `memAvailableKb` | {'int': 3928} |
| `memTotalKb` | {'int': 3928} |
| `otherPssKb` | {'int': 3928} |
| `processes` | {'int': 3928} |
| `pssFallbackProcesses` | {'int': 3928} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
