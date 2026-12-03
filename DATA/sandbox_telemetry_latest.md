# sandbox_telemetry_parse — 2026-12-04 00:47:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=660716 lines=1469
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1459 |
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
| `chromeBrowserPssKb` | {'int': 1459} |
| `chromeGpuPssKb` | {'int': 1459} |
| `chromeOtherPssKb` | {'int': 1459} |
| `chromeProcesses` | {'int': 1459} |
| `chromeProfiles` | {'int': 1459} |
| `chromeRendererMaxPssKb` | {'int': 1459} |
| `chromeRendererPssKb` | {'int': 1459} |
| `chromeRenderers` | {'int': 1459} |
| `chromeTabs` | {'int': 1459} |
| `chromeTabsProbedProfiles` | {'int': 1459} |
| `chromeUtilityPssKb` | {'int': 1459} |
| `desktopPssKb` | {'int': 1459} |
| `hostPssKb` | {'int': 1459} |
| `kind` | {'str': 1459} |
| `memAvailableKb` | {'int': 1459} |
| `memTotalKb` | {'int': 1459} |
| `otherPssKb` | {'int': 1459} |
| `processes` | {'int': 1459} |
| `pssFallbackProcesses` | {'int': 1459} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
