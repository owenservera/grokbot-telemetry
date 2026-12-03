# sandbox_telemetry_parse — 2026-12-03 06:17:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=301587 lines=675
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 665 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 665} |
| `chromeGpuPssKb` | {'int': 665} |
| `chromeOtherPssKb` | {'int': 665} |
| `chromeProcesses` | {'int': 665} |
| `chromeProfiles` | {'int': 665} |
| `chromeRendererMaxPssKb` | {'int': 665} |
| `chromeRendererPssKb` | {'int': 665} |
| `chromeRenderers` | {'int': 665} |
| `chromeTabs` | {'int': 665} |
| `chromeTabsProbedProfiles` | {'int': 665} |
| `chromeUtilityPssKb` | {'int': 665} |
| `desktopPssKb` | {'int': 665} |
| `hostPssKb` | {'int': 665} |
| `kind` | {'str': 665} |
| `memAvailableKb` | {'int': 665} |
| `memTotalKb` | {'int': 665} |
| `otherPssKb` | {'int': 665} |
| `processes` | {'int': 665} |
| `pssFallbackProcesses` | {'int': 665} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
