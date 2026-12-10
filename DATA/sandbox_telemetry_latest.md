# sandbox_telemetry_parse — 2026-12-10 13:04:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3718855 lines=8233
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8217 |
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
| `chromeBrowserPssKb` | {'int': 8217} |
| `chromeGpuPssKb` | {'int': 8217} |
| `chromeOtherPssKb` | {'int': 8217} |
| `chromeProcesses` | {'int': 8217} |
| `chromeProfiles` | {'int': 8217} |
| `chromeRendererMaxPssKb` | {'int': 8217} |
| `chromeRendererPssKb` | {'int': 8217} |
| `chromeRenderers` | {'int': 8217} |
| `chromeTabs` | {'int': 8217} |
| `chromeTabsProbedProfiles` | {'int': 8217} |
| `chromeUtilityPssKb` | {'int': 8217} |
| `desktopPssKb` | {'int': 8217} |
| `hostPssKb` | {'int': 8217} |
| `kind` | {'str': 8217} |
| `memAvailableKb` | {'int': 8217} |
| `memTotalKb` | {'int': 8217} |
| `otherPssKb` | {'int': 8217} |
| `processes` | {'int': 8217} |
| `pssFallbackProcesses` | {'int': 8217} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
