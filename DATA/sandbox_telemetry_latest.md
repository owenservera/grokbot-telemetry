# sandbox_telemetry_parse — 2026-12-07 16:21:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2330629 lines=5162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5150 |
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
| `chromeBrowserPssKb` | {'int': 5150} |
| `chromeGpuPssKb` | {'int': 5150} |
| `chromeOtherPssKb` | {'int': 5150} |
| `chromeProcesses` | {'int': 5150} |
| `chromeProfiles` | {'int': 5150} |
| `chromeRendererMaxPssKb` | {'int': 5150} |
| `chromeRendererPssKb` | {'int': 5150} |
| `chromeRenderers` | {'int': 5150} |
| `chromeTabs` | {'int': 5150} |
| `chromeTabsProbedProfiles` | {'int': 5150} |
| `chromeUtilityPssKb` | {'int': 5150} |
| `desktopPssKb` | {'int': 5150} |
| `hostPssKb` | {'int': 5150} |
| `kind` | {'str': 5150} |
| `memAvailableKb` | {'int': 5150} |
| `memTotalKb` | {'int': 5150} |
| `otherPssKb` | {'int': 5150} |
| `processes` | {'int': 5150} |
| `pssFallbackProcesses` | {'int': 5150} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
