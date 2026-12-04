# sandbox_telemetry_parse — 2026-12-05 00:00:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1106294 lines=2456
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2444 |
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
| `chromeBrowserPssKb` | {'int': 2444} |
| `chromeGpuPssKb` | {'int': 2444} |
| `chromeOtherPssKb` | {'int': 2444} |
| `chromeProcesses` | {'int': 2444} |
| `chromeProfiles` | {'int': 2444} |
| `chromeRendererMaxPssKb` | {'int': 2444} |
| `chromeRendererPssKb` | {'int': 2444} |
| `chromeRenderers` | {'int': 2444} |
| `chromeTabs` | {'int': 2444} |
| `chromeTabsProbedProfiles` | {'int': 2444} |
| `chromeUtilityPssKb` | {'int': 2444} |
| `desktopPssKb` | {'int': 2444} |
| `hostPssKb` | {'int': 2444} |
| `kind` | {'str': 2444} |
| `memAvailableKb` | {'int': 2444} |
| `memTotalKb` | {'int': 2444} |
| `otherPssKb` | {'int': 2444} |
| `processes` | {'int': 2444} |
| `pssFallbackProcesses` | {'int': 2444} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
