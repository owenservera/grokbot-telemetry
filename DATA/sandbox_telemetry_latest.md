# sandbox_telemetry_parse — 2026-12-10 07:42:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3610157 lines=7993
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7977 |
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
| `chromeBrowserPssKb` | {'int': 7977} |
| `chromeGpuPssKb` | {'int': 7977} |
| `chromeOtherPssKb` | {'int': 7977} |
| `chromeProcesses` | {'int': 7977} |
| `chromeProfiles` | {'int': 7977} |
| `chromeRendererMaxPssKb` | {'int': 7977} |
| `chromeRendererPssKb` | {'int': 7977} |
| `chromeRenderers` | {'int': 7977} |
| `chromeTabs` | {'int': 7977} |
| `chromeTabsProbedProfiles` | {'int': 7977} |
| `chromeUtilityPssKb` | {'int': 7977} |
| `desktopPssKb` | {'int': 7977} |
| `hostPssKb` | {'int': 7977} |
| `kind` | {'str': 7977} |
| `memAvailableKb` | {'int': 7977} |
| `memTotalKb` | {'int': 7977} |
| `otherPssKb` | {'int': 7977} |
| `processes` | {'int': 7977} |
| `pssFallbackProcesses` | {'int': 7977} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
