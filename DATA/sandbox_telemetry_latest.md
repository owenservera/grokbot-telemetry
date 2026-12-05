# sandbox_telemetry_parse — 2026-12-05 07:56:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1243293 lines=2759
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2747 |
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
| `chromeBrowserPssKb` | {'int': 2747} |
| `chromeGpuPssKb` | {'int': 2747} |
| `chromeOtherPssKb` | {'int': 2747} |
| `chromeProcesses` | {'int': 2747} |
| `chromeProfiles` | {'int': 2747} |
| `chromeRendererMaxPssKb` | {'int': 2747} |
| `chromeRendererPssKb` | {'int': 2747} |
| `chromeRenderers` | {'int': 2747} |
| `chromeTabs` | {'int': 2747} |
| `chromeTabsProbedProfiles` | {'int': 2747} |
| `chromeUtilityPssKb` | {'int': 2747} |
| `desktopPssKb` | {'int': 2747} |
| `hostPssKb` | {'int': 2747} |
| `kind` | {'str': 2747} |
| `memAvailableKb` | {'int': 2747} |
| `memTotalKb` | {'int': 2747} |
| `otherPssKb` | {'int': 2747} |
| `processes` | {'int': 2747} |
| `pssFallbackProcesses` | {'int': 2747} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
