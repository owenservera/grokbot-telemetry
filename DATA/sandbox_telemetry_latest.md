# sandbox_telemetry_parse — 2026-12-07 14:01:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2289425 lines=5071
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5059 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5059} |
| `chromeGpuPssKb` | {'int': 5059} |
| `chromeOtherPssKb` | {'int': 5059} |
| `chromeProcesses` | {'int': 5059} |
| `chromeProfiles` | {'int': 5059} |
| `chromeRendererMaxPssKb` | {'int': 5059} |
| `chromeRendererPssKb` | {'int': 5059} |
| `chromeRenderers` | {'int': 5059} |
| `chromeTabs` | {'int': 5059} |
| `chromeTabsProbedProfiles` | {'int': 5059} |
| `chromeUtilityPssKb` | {'int': 5059} |
| `desktopPssKb` | {'int': 5059} |
| `hostPssKb` | {'int': 5059} |
| `kind` | {'str': 5059} |
| `memAvailableKb` | {'int': 5059} |
| `memTotalKb` | {'int': 5059} |
| `otherPssKb` | {'int': 5059} |
| `processes` | {'int': 5059} |
| `pssFallbackProcesses` | {'int': 5059} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
