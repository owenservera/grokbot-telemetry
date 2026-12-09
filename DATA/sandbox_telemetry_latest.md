# sandbox_telemetry_parse — 2026-12-09 08:49:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3148906 lines=6972
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6958 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6958} |
| `chromeGpuPssKb` | {'int': 6958} |
| `chromeOtherPssKb` | {'int': 6958} |
| `chromeProcesses` | {'int': 6958} |
| `chromeProfiles` | {'int': 6958} |
| `chromeRendererMaxPssKb` | {'int': 6958} |
| `chromeRendererPssKb` | {'int': 6958} |
| `chromeRenderers` | {'int': 6958} |
| `chromeTabs` | {'int': 6958} |
| `chromeTabsProbedProfiles` | {'int': 6958} |
| `chromeUtilityPssKb` | {'int': 6958} |
| `desktopPssKb` | {'int': 6958} |
| `hostPssKb` | {'int': 6958} |
| `kind` | {'str': 6958} |
| `memAvailableKb` | {'int': 6958} |
| `memTotalKb` | {'int': 6958} |
| `otherPssKb` | {'int': 6958} |
| `processes` | {'int': 6958} |
| `pssFallbackProcesses` | {'int': 6958} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
