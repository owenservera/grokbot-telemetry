# sandbox_telemetry_parse — 2026-12-04 01:44:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=674279 lines=1499
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1489 |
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
| `chromeBrowserPssKb` | {'int': 1489} |
| `chromeGpuPssKb` | {'int': 1489} |
| `chromeOtherPssKb` | {'int': 1489} |
| `chromeProcesses` | {'int': 1489} |
| `chromeProfiles` | {'int': 1489} |
| `chromeRendererMaxPssKb` | {'int': 1489} |
| `chromeRendererPssKb` | {'int': 1489} |
| `chromeRenderers` | {'int': 1489} |
| `chromeTabs` | {'int': 1489} |
| `chromeTabsProbedProfiles` | {'int': 1489} |
| `chromeUtilityPssKb` | {'int': 1489} |
| `desktopPssKb` | {'int': 1489} |
| `hostPssKb` | {'int': 1489} |
| `kind` | {'str': 1489} |
| `memAvailableKb` | {'int': 1489} |
| `memTotalKb` | {'int': 1489} |
| `otherPssKb` | {'int': 1489} |
| `processes` | {'int': 1489} |
| `pssFallbackProcesses` | {'int': 1489} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
