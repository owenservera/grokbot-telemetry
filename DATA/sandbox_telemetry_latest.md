# sandbox_telemetry_parse — 2026-12-01 14:04:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2343781 lines=5187
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5179 |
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
| `chromeBrowserPssKb` | {'int': 5179} |
| `chromeGpuPssKb` | {'int': 5179} |
| `chromeOtherPssKb` | {'int': 5179} |
| `chromeProcesses` | {'int': 5179} |
| `chromeProfiles` | {'int': 5179} |
| `chromeRendererMaxPssKb` | {'int': 5179} |
| `chromeRendererPssKb` | {'int': 5179} |
| `chromeRenderers` | {'int': 5179} |
| `chromeTabs` | {'int': 5179} |
| `chromeTabsProbedProfiles` | {'int': 5179} |
| `chromeUtilityPssKb` | {'int': 5179} |
| `desktopPssKb` | {'int': 5179} |
| `hostPssKb` | {'int': 5179} |
| `kind` | {'str': 5179} |
| `memAvailableKb` | {'int': 5179} |
| `memTotalKb` | {'int': 5179} |
| `otherPssKb` | {'int': 5179} |
| `processes` | {'int': 5179} |
| `pssFallbackProcesses` | {'int': 5179} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
