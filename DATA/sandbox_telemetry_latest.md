# sandbox_telemetry_parse — 2026-12-01 11:00:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2283190 lines=5053
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5045 |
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
| `chromeBrowserPssKb` | {'int': 5045} |
| `chromeGpuPssKb` | {'int': 5045} |
| `chromeOtherPssKb` | {'int': 5045} |
| `chromeProcesses` | {'int': 5045} |
| `chromeProfiles` | {'int': 5045} |
| `chromeRendererMaxPssKb` | {'int': 5045} |
| `chromeRendererPssKb` | {'int': 5045} |
| `chromeRenderers` | {'int': 5045} |
| `chromeTabs` | {'int': 5045} |
| `chromeTabsProbedProfiles` | {'int': 5045} |
| `chromeUtilityPssKb` | {'int': 5045} |
| `desktopPssKb` | {'int': 5045} |
| `hostPssKb` | {'int': 5045} |
| `kind` | {'str': 5045} |
| `memAvailableKb` | {'int': 5045} |
| `memTotalKb` | {'int': 5045} |
| `otherPssKb` | {'int': 5045} |
| `processes` | {'int': 5045} |
| `pssFallbackProcesses` | {'int': 5045} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
