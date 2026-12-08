# sandbox_telemetry_parse — 2026-12-08 13:10:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2766994 lines=6126
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6114 |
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
| `chromeBrowserPssKb` | {'int': 6114} |
| `chromeGpuPssKb` | {'int': 6114} |
| `chromeOtherPssKb` | {'int': 6114} |
| `chromeProcesses` | {'int': 6114} |
| `chromeProfiles` | {'int': 6114} |
| `chromeRendererMaxPssKb` | {'int': 6114} |
| `chromeRendererPssKb` | {'int': 6114} |
| `chromeRenderers` | {'int': 6114} |
| `chromeTabs` | {'int': 6114} |
| `chromeTabsProbedProfiles` | {'int': 6114} |
| `chromeUtilityPssKb` | {'int': 6114} |
| `desktopPssKb` | {'int': 6114} |
| `hostPssKb` | {'int': 6114} |
| `kind` | {'str': 6114} |
| `memAvailableKb` | {'int': 6114} |
| `memTotalKb` | {'int': 6114} |
| `otherPssKb` | {'int': 6114} |
| `processes` | {'int': 6114} |
| `pssFallbackProcesses` | {'int': 6114} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
