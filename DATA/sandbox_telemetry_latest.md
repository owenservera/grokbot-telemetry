# sandbox_telemetry_parse — 2026-12-02 01:41:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2557409 lines=5661
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5651 |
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
| `chromeBrowserPssKb` | {'int': 5651} |
| `chromeGpuPssKb` | {'int': 5651} |
| `chromeOtherPssKb` | {'int': 5651} |
| `chromeProcesses` | {'int': 5651} |
| `chromeProfiles` | {'int': 5651} |
| `chromeRendererMaxPssKb` | {'int': 5651} |
| `chromeRendererPssKb` | {'int': 5651} |
| `chromeRenderers` | {'int': 5651} |
| `chromeTabs` | {'int': 5651} |
| `chromeTabsProbedProfiles` | {'int': 5651} |
| `chromeUtilityPssKb` | {'int': 5651} |
| `desktopPssKb` | {'int': 5651} |
| `hostPssKb` | {'int': 5651} |
| `kind` | {'str': 5651} |
| `memAvailableKb` | {'int': 5651} |
| `memTotalKb` | {'int': 5651} |
| `otherPssKb` | {'int': 5651} |
| `processes` | {'int': 5651} |
| `pssFallbackProcesses` | {'int': 5651} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
