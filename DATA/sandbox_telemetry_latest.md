# sandbox_telemetry_parse — 2026-12-07 22:08:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2442041 lines=5408
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5396 |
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
| `chromeBrowserPssKb` | {'int': 5396} |
| `chromeGpuPssKb` | {'int': 5396} |
| `chromeOtherPssKb` | {'int': 5396} |
| `chromeProcesses` | {'int': 5396} |
| `chromeProfiles` | {'int': 5396} |
| `chromeRendererMaxPssKb` | {'int': 5396} |
| `chromeRendererPssKb` | {'int': 5396} |
| `chromeRenderers` | {'int': 5396} |
| `chromeTabs` | {'int': 5396} |
| `chromeTabsProbedProfiles` | {'int': 5396} |
| `chromeUtilityPssKb` | {'int': 5396} |
| `desktopPssKb` | {'int': 5396} |
| `hostPssKb` | {'int': 5396} |
| `kind` | {'str': 5396} |
| `memAvailableKb` | {'int': 5396} |
| `memTotalKb` | {'int': 5396} |
| `otherPssKb` | {'int': 5396} |
| `processes` | {'int': 5396} |
| `pssFallbackProcesses` | {'int': 5396} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
