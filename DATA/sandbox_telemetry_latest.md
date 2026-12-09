# sandbox_telemetry_parse — 2026-12-09 17:57:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3331413 lines=7377
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7361 |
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
| `chromeBrowserPssKb` | {'int': 7361} |
| `chromeGpuPssKb` | {'int': 7361} |
| `chromeOtherPssKb` | {'int': 7361} |
| `chromeProcesses` | {'int': 7361} |
| `chromeProfiles` | {'int': 7361} |
| `chromeRendererMaxPssKb` | {'int': 7361} |
| `chromeRendererPssKb` | {'int': 7361} |
| `chromeRenderers` | {'int': 7361} |
| `chromeTabs` | {'int': 7361} |
| `chromeTabsProbedProfiles` | {'int': 7361} |
| `chromeUtilityPssKb` | {'int': 7361} |
| `desktopPssKb` | {'int': 7361} |
| `hostPssKb` | {'int': 7361} |
| `kind` | {'str': 7361} |
| `memAvailableKb` | {'int': 7361} |
| `memTotalKb` | {'int': 7361} |
| `otherPssKb` | {'int': 7361} |
| `processes` | {'int': 7361} |
| `pssFallbackProcesses` | {'int': 7361} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
