# sandbox_telemetry_parse — 2026-12-01 09:17:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2248827 lines=4977
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4969 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4969} |
| `chromeGpuPssKb` | {'int': 4969} |
| `chromeOtherPssKb` | {'int': 4969} |
| `chromeProcesses` | {'int': 4969} |
| `chromeProfiles` | {'int': 4969} |
| `chromeRendererMaxPssKb` | {'int': 4969} |
| `chromeRendererPssKb` | {'int': 4969} |
| `chromeRenderers` | {'int': 4969} |
| `chromeTabs` | {'int': 4969} |
| `chromeTabsProbedProfiles` | {'int': 4969} |
| `chromeUtilityPssKb` | {'int': 4969} |
| `desktopPssKb` | {'int': 4969} |
| `hostPssKb` | {'int': 4969} |
| `kind` | {'str': 4969} |
| `memAvailableKb` | {'int': 4969} |
| `memTotalKb` | {'int': 4969} |
| `otherPssKb` | {'int': 4969} |
| `processes` | {'int': 4969} |
| `pssFallbackProcesses` | {'int': 4969} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
