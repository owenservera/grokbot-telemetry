# sandbox_telemetry_parse — 2026-12-10 15:39:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3771848 lines=8350
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8334 |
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
| `chromeBrowserPssKb` | {'int': 8334} |
| `chromeGpuPssKb` | {'int': 8334} |
| `chromeOtherPssKb` | {'int': 8334} |
| `chromeProcesses` | {'int': 8334} |
| `chromeProfiles` | {'int': 8334} |
| `chromeRendererMaxPssKb` | {'int': 8334} |
| `chromeRendererPssKb` | {'int': 8334} |
| `chromeRenderers` | {'int': 8334} |
| `chromeTabs` | {'int': 8334} |
| `chromeTabsProbedProfiles` | {'int': 8334} |
| `chromeUtilityPssKb` | {'int': 8334} |
| `desktopPssKb` | {'int': 8334} |
| `hostPssKb` | {'int': 8334} |
| `kind` | {'str': 8334} |
| `memAvailableKb` | {'int': 8334} |
| `memTotalKb` | {'int': 8334} |
| `otherPssKb` | {'int': 8334} |
| `processes` | {'int': 8334} |
| `pssFallbackProcesses` | {'int': 8334} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
