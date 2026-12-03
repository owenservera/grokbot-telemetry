# sandbox_telemetry_parse — 2026-12-03 04:05:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=262702 lines=589
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 579 |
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
| `chromeBrowserPssKb` | {'int': 579} |
| `chromeGpuPssKb` | {'int': 579} |
| `chromeOtherPssKb` | {'int': 579} |
| `chromeProcesses` | {'int': 579} |
| `chromeProfiles` | {'int': 579} |
| `chromeRendererMaxPssKb` | {'int': 579} |
| `chromeRendererPssKb` | {'int': 579} |
| `chromeRenderers` | {'int': 579} |
| `chromeTabs` | {'int': 579} |
| `chromeTabsProbedProfiles` | {'int': 579} |
| `chromeUtilityPssKb` | {'int': 579} |
| `desktopPssKb` | {'int': 579} |
| `hostPssKb` | {'int': 579} |
| `kind` | {'str': 579} |
| `memAvailableKb` | {'int': 579} |
| `memTotalKb` | {'int': 579} |
| `otherPssKb` | {'int': 579} |
| `processes` | {'int': 579} |
| `pssFallbackProcesses` | {'int': 579} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
