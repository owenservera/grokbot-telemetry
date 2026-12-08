# sandbox_telemetry_parse — 2026-12-08 07:13:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2644394 lines=5855
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5843 |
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
| `chromeBrowserPssKb` | {'int': 5843} |
| `chromeGpuPssKb` | {'int': 5843} |
| `chromeOtherPssKb` | {'int': 5843} |
| `chromeProcesses` | {'int': 5843} |
| `chromeProfiles` | {'int': 5843} |
| `chromeRendererMaxPssKb` | {'int': 5843} |
| `chromeRendererPssKb` | {'int': 5843} |
| `chromeRenderers` | {'int': 5843} |
| `chromeTabs` | {'int': 5843} |
| `chromeTabsProbedProfiles` | {'int': 5843} |
| `chromeUtilityPssKb` | {'int': 5843} |
| `desktopPssKb` | {'int': 5843} |
| `hostPssKb` | {'int': 5843} |
| `kind` | {'str': 5843} |
| `memAvailableKb` | {'int': 5843} |
| `memTotalKb` | {'int': 5843} |
| `otherPssKb` | {'int': 5843} |
| `processes` | {'int': 5843} |
| `pssFallbackProcesses` | {'int': 5843} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
