# sandbox_telemetry_parse — 2026-12-02 10:42:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2737374 lines=6059
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6049 |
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
| `chromeBrowserPssKb` | {'int': 6049} |
| `chromeGpuPssKb` | {'int': 6049} |
| `chromeOtherPssKb` | {'int': 6049} |
| `chromeProcesses` | {'int': 6049} |
| `chromeProfiles` | {'int': 6049} |
| `chromeRendererMaxPssKb` | {'int': 6049} |
| `chromeRendererPssKb` | {'int': 6049} |
| `chromeRenderers` | {'int': 6049} |
| `chromeTabs` | {'int': 6049} |
| `chromeTabsProbedProfiles` | {'int': 6049} |
| `chromeUtilityPssKb` | {'int': 6049} |
| `desktopPssKb` | {'int': 6049} |
| `hostPssKb` | {'int': 6049} |
| `kind` | {'str': 6049} |
| `memAvailableKb` | {'int': 6049} |
| `memTotalKb` | {'int': 6049} |
| `otherPssKb` | {'int': 6049} |
| `processes` | {'int': 6049} |
| `pssFallbackProcesses` | {'int': 6049} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
