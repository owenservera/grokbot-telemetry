# sandbox_telemetry_parse — 2026-12-10 09:11:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3640956 lines=8061
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8045 |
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
| `chromeBrowserPssKb` | {'int': 8045} |
| `chromeGpuPssKb` | {'int': 8045} |
| `chromeOtherPssKb` | {'int': 8045} |
| `chromeProcesses` | {'int': 8045} |
| `chromeProfiles` | {'int': 8045} |
| `chromeRendererMaxPssKb` | {'int': 8045} |
| `chromeRendererPssKb` | {'int': 8045} |
| `chromeRenderers` | {'int': 8045} |
| `chromeTabs` | {'int': 8045} |
| `chromeTabsProbedProfiles` | {'int': 8045} |
| `chromeUtilityPssKb` | {'int': 8045} |
| `desktopPssKb` | {'int': 8045} |
| `hostPssKb` | {'int': 8045} |
| `kind` | {'str': 8045} |
| `memAvailableKb` | {'int': 8045} |
| `memTotalKb` | {'int': 8045} |
| `otherPssKb` | {'int': 8045} |
| `processes` | {'int': 8045} |
| `pssFallbackProcesses` | {'int': 8045} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
