# sandbox_telemetry_parse — 2026-12-02 12:04:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2759526 lines=6108
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6098 |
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
| `chromeBrowserPssKb` | {'int': 6098} |
| `chromeGpuPssKb` | {'int': 6098} |
| `chromeOtherPssKb` | {'int': 6098} |
| `chromeProcesses` | {'int': 6098} |
| `chromeProfiles` | {'int': 6098} |
| `chromeRendererMaxPssKb` | {'int': 6098} |
| `chromeRendererPssKb` | {'int': 6098} |
| `chromeRenderers` | {'int': 6098} |
| `chromeTabs` | {'int': 6098} |
| `chromeTabsProbedProfiles` | {'int': 6098} |
| `chromeUtilityPssKb` | {'int': 6098} |
| `desktopPssKb` | {'int': 6098} |
| `hostPssKb` | {'int': 6098} |
| `kind` | {'str': 6098} |
| `memAvailableKb` | {'int': 6098} |
| `memTotalKb` | {'int': 6098} |
| `otherPssKb` | {'int': 6098} |
| `processes` | {'int': 6098} |
| `pssFallbackProcesses` | {'int': 6098} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
