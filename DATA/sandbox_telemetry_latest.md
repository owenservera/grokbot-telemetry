# sandbox_telemetry_parse — 2026-12-10 19:01:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3839474 lines=8501
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8483 |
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
| `chromeBrowserPssKb` | {'int': 8483} |
| `chromeGpuPssKb` | {'int': 8483} |
| `chromeOtherPssKb` | {'int': 8483} |
| `chromeProcesses` | {'int': 8483} |
| `chromeProfiles` | {'int': 8483} |
| `chromeRendererMaxPssKb` | {'int': 8483} |
| `chromeRendererPssKb` | {'int': 8483} |
| `chromeRenderers` | {'int': 8483} |
| `chromeTabs` | {'int': 8483} |
| `chromeTabsProbedProfiles` | {'int': 8483} |
| `chromeUtilityPssKb` | {'int': 8483} |
| `desktopPssKb` | {'int': 8483} |
| `hostPssKb` | {'int': 8483} |
| `kind` | {'str': 8483} |
| `memAvailableKb` | {'int': 8483} |
| `memTotalKb` | {'int': 8483} |
| `otherPssKb` | {'int': 8483} |
| `processes` | {'int': 8483} |
| `pssFallbackProcesses` | {'int': 8483} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
