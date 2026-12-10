# sandbox_telemetry_parse — 2026-12-10 10:09:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3659068 lines=8101
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8085 |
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
| `chromeBrowserPssKb` | {'int': 8085} |
| `chromeGpuPssKb` | {'int': 8085} |
| `chromeOtherPssKb` | {'int': 8085} |
| `chromeProcesses` | {'int': 8085} |
| `chromeProfiles` | {'int': 8085} |
| `chromeRendererMaxPssKb` | {'int': 8085} |
| `chromeRendererPssKb` | {'int': 8085} |
| `chromeRenderers` | {'int': 8085} |
| `chromeTabs` | {'int': 8085} |
| `chromeTabsProbedProfiles` | {'int': 8085} |
| `chromeUtilityPssKb` | {'int': 8085} |
| `desktopPssKb` | {'int': 8085} |
| `hostPssKb` | {'int': 8085} |
| `kind` | {'str': 8085} |
| `memAvailableKb` | {'int': 8085} |
| `memTotalKb` | {'int': 8085} |
| `otherPssKb` | {'int': 8085} |
| `processes` | {'int': 8085} |
| `pssFallbackProcesses` | {'int': 8085} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
