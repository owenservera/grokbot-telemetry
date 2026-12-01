# sandbox_telemetry_parse — 2026-12-01 17:42:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2413619 lines=5343
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5333 |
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
| `chromeBrowserPssKb` | {'int': 5333} |
| `chromeGpuPssKb` | {'int': 5333} |
| `chromeOtherPssKb` | {'int': 5333} |
| `chromeProcesses` | {'int': 5333} |
| `chromeProfiles` | {'int': 5333} |
| `chromeRendererMaxPssKb` | {'int': 5333} |
| `chromeRendererPssKb` | {'int': 5333} |
| `chromeRenderers` | {'int': 5333} |
| `chromeTabs` | {'int': 5333} |
| `chromeTabsProbedProfiles` | {'int': 5333} |
| `chromeUtilityPssKb` | {'int': 5333} |
| `desktopPssKb` | {'int': 5333} |
| `hostPssKb` | {'int': 5333} |
| `kind` | {'str': 5333} |
| `memAvailableKb` | {'int': 5333} |
| `memTotalKb` | {'int': 5333} |
| `otherPssKb` | {'int': 5333} |
| `processes` | {'int': 5333} |
| `pssFallbackProcesses` | {'int': 5333} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
