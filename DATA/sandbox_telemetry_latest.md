# sandbox_telemetry_parse — 2026-12-10 11:47:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3692587 lines=8175
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8159 |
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
| `chromeBrowserPssKb` | {'int': 8159} |
| `chromeGpuPssKb` | {'int': 8159} |
| `chromeOtherPssKb` | {'int': 8159} |
| `chromeProcesses` | {'int': 8159} |
| `chromeProfiles` | {'int': 8159} |
| `chromeRendererMaxPssKb` | {'int': 8159} |
| `chromeRendererPssKb` | {'int': 8159} |
| `chromeRenderers` | {'int': 8159} |
| `chromeTabs` | {'int': 8159} |
| `chromeTabsProbedProfiles` | {'int': 8159} |
| `chromeUtilityPssKb` | {'int': 8159} |
| `desktopPssKb` | {'int': 8159} |
| `hostPssKb` | {'int': 8159} |
| `kind` | {'str': 8159} |
| `memAvailableKb` | {'int': 8159} |
| `memTotalKb` | {'int': 8159} |
| `otherPssKb` | {'int': 8159} |
| `processes` | {'int': 8159} |
| `pssFallbackProcesses` | {'int': 8159} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
