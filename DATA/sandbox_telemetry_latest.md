# sandbox_telemetry_parse — 2026-12-01 17:18:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2404112 lines=5322
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5312 |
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
| `chromeBrowserPssKb` | {'int': 5312} |
| `chromeGpuPssKb` | {'int': 5312} |
| `chromeOtherPssKb` | {'int': 5312} |
| `chromeProcesses` | {'int': 5312} |
| `chromeProfiles` | {'int': 5312} |
| `chromeRendererMaxPssKb` | {'int': 5312} |
| `chromeRendererPssKb` | {'int': 5312} |
| `chromeRenderers` | {'int': 5312} |
| `chromeTabs` | {'int': 5312} |
| `chromeTabsProbedProfiles` | {'int': 5312} |
| `chromeUtilityPssKb` | {'int': 5312} |
| `desktopPssKb` | {'int': 5312} |
| `hostPssKb` | {'int': 5312} |
| `kind` | {'str': 5312} |
| `memAvailableKb` | {'int': 5312} |
| `memTotalKb` | {'int': 5312} |
| `otherPssKb` | {'int': 5312} |
| `processes` | {'int': 5312} |
| `pssFallbackProcesses` | {'int': 5312} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
