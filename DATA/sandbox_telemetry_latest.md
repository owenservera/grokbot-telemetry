# sandbox_telemetry_parse — 2026-12-09 21:44:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3403883 lines=7537
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7521 |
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
| `chromeBrowserPssKb` | {'int': 7521} |
| `chromeGpuPssKb` | {'int': 7521} |
| `chromeOtherPssKb` | {'int': 7521} |
| `chromeProcesses` | {'int': 7521} |
| `chromeProfiles` | {'int': 7521} |
| `chromeRendererMaxPssKb` | {'int': 7521} |
| `chromeRendererPssKb` | {'int': 7521} |
| `chromeRenderers` | {'int': 7521} |
| `chromeTabs` | {'int': 7521} |
| `chromeTabsProbedProfiles` | {'int': 7521} |
| `chromeUtilityPssKb` | {'int': 7521} |
| `desktopPssKb` | {'int': 7521} |
| `hostPssKb` | {'int': 7521} |
| `kind` | {'str': 7521} |
| `memAvailableKb` | {'int': 7521} |
| `memTotalKb` | {'int': 7521} |
| `otherPssKb` | {'int': 7521} |
| `processes` | {'int': 7521} |
| `pssFallbackProcesses` | {'int': 7521} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
