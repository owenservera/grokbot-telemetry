# sandbox_telemetry_parse — 2026-12-10 21:05:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3884764 lines=8601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8583 |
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
| `chromeBrowserPssKb` | {'int': 8583} |
| `chromeGpuPssKb` | {'int': 8583} |
| `chromeOtherPssKb` | {'int': 8583} |
| `chromeProcesses` | {'int': 8583} |
| `chromeProfiles` | {'int': 8583} |
| `chromeRendererMaxPssKb` | {'int': 8583} |
| `chromeRendererPssKb` | {'int': 8583} |
| `chromeRenderers` | {'int': 8583} |
| `chromeTabs` | {'int': 8583} |
| `chromeTabsProbedProfiles` | {'int': 8583} |
| `chromeUtilityPssKb` | {'int': 8583} |
| `desktopPssKb` | {'int': 8583} |
| `hostPssKb` | {'int': 8583} |
| `kind` | {'str': 8583} |
| `memAvailableKb` | {'int': 8583} |
| `memTotalKb` | {'int': 8583} |
| `otherPssKb` | {'int': 8583} |
| `processes` | {'int': 8583} |
| `pssFallbackProcesses` | {'int': 8583} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
