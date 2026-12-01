# sandbox_telemetry_parse — 2026-12-01 21:06:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2469678 lines=5467
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5457 |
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
| `chromeBrowserPssKb` | {'int': 5457} |
| `chromeGpuPssKb` | {'int': 5457} |
| `chromeOtherPssKb` | {'int': 5457} |
| `chromeProcesses` | {'int': 5457} |
| `chromeProfiles` | {'int': 5457} |
| `chromeRendererMaxPssKb` | {'int': 5457} |
| `chromeRendererPssKb` | {'int': 5457} |
| `chromeRenderers` | {'int': 5457} |
| `chromeTabs` | {'int': 5457} |
| `chromeTabsProbedProfiles` | {'int': 5457} |
| `chromeUtilityPssKb` | {'int': 5457} |
| `desktopPssKb` | {'int': 5457} |
| `hostPssKb` | {'int': 5457} |
| `kind` | {'str': 5457} |
| `memAvailableKb` | {'int': 5457} |
| `memTotalKb` | {'int': 5457} |
| `otherPssKb` | {'int': 5457} |
| `processes` | {'int': 5457} |
| `pssFallbackProcesses` | {'int': 5457} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
