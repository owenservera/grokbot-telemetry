# sandbox_telemetry_parse — 2026-12-10 13:09:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3720214 lines=8236
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8220 |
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
| `chromeBrowserPssKb` | {'int': 8220} |
| `chromeGpuPssKb` | {'int': 8220} |
| `chromeOtherPssKb` | {'int': 8220} |
| `chromeProcesses` | {'int': 8220} |
| `chromeProfiles` | {'int': 8220} |
| `chromeRendererMaxPssKb` | {'int': 8220} |
| `chromeRendererPssKb` | {'int': 8220} |
| `chromeRenderers` | {'int': 8220} |
| `chromeTabs` | {'int': 8220} |
| `chromeTabsProbedProfiles` | {'int': 8220} |
| `chromeUtilityPssKb` | {'int': 8220} |
| `desktopPssKb` | {'int': 8220} |
| `hostPssKb` | {'int': 8220} |
| `kind` | {'str': 8220} |
| `memAvailableKb` | {'int': 8220} |
| `memTotalKb` | {'int': 8220} |
| `otherPssKb` | {'int': 8220} |
| `processes` | {'int': 8220} |
| `pssFallbackProcesses` | {'int': 8220} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
