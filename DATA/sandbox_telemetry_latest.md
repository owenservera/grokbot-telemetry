# sandbox_telemetry_parse — 2026-12-08 00:42:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2497727 lines=5531
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5519 |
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
| `chromeBrowserPssKb` | {'int': 5519} |
| `chromeGpuPssKb` | {'int': 5519} |
| `chromeOtherPssKb` | {'int': 5519} |
| `chromeProcesses` | {'int': 5519} |
| `chromeProfiles` | {'int': 5519} |
| `chromeRendererMaxPssKb` | {'int': 5519} |
| `chromeRendererPssKb` | {'int': 5519} |
| `chromeRenderers` | {'int': 5519} |
| `chromeTabs` | {'int': 5519} |
| `chromeTabsProbedProfiles` | {'int': 5519} |
| `chromeUtilityPssKb` | {'int': 5519} |
| `desktopPssKb` | {'int': 5519} |
| `hostPssKb` | {'int': 5519} |
| `kind` | {'str': 5519} |
| `memAvailableKb` | {'int': 5519} |
| `memTotalKb` | {'int': 5519} |
| `otherPssKb` | {'int': 5519} |
| `processes` | {'int': 5519} |
| `pssFallbackProcesses` | {'int': 5519} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
