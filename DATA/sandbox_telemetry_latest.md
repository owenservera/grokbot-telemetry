# sandbox_telemetry_parse — 2026-12-08 13:31:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2772871 lines=6139
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6127 |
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
| `chromeBrowserPssKb` | {'int': 6127} |
| `chromeGpuPssKb` | {'int': 6127} |
| `chromeOtherPssKb` | {'int': 6127} |
| `chromeProcesses` | {'int': 6127} |
| `chromeProfiles` | {'int': 6127} |
| `chromeRendererMaxPssKb` | {'int': 6127} |
| `chromeRendererPssKb` | {'int': 6127} |
| `chromeRenderers` | {'int': 6127} |
| `chromeTabs` | {'int': 6127} |
| `chromeTabsProbedProfiles` | {'int': 6127} |
| `chromeUtilityPssKb` | {'int': 6127} |
| `desktopPssKb` | {'int': 6127} |
| `hostPssKb` | {'int': 6127} |
| `kind` | {'str': 6127} |
| `memAvailableKb` | {'int': 6127} |
| `memTotalKb` | {'int': 6127} |
| `otherPssKb` | {'int': 6127} |
| `processes` | {'int': 6127} |
| `pssFallbackProcesses` | {'int': 6127} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
