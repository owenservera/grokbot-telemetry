# sandbox_telemetry_parse — 2026-12-02 12:26:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2767221 lines=6125
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6115 |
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
| `chromeBrowserPssKb` | {'int': 6115} |
| `chromeGpuPssKb` | {'int': 6115} |
| `chromeOtherPssKb` | {'int': 6115} |
| `chromeProcesses` | {'int': 6115} |
| `chromeProfiles` | {'int': 6115} |
| `chromeRendererMaxPssKb` | {'int': 6115} |
| `chromeRendererPssKb` | {'int': 6115} |
| `chromeRenderers` | {'int': 6115} |
| `chromeTabs` | {'int': 6115} |
| `chromeTabsProbedProfiles` | {'int': 6115} |
| `chromeUtilityPssKb` | {'int': 6115} |
| `desktopPssKb` | {'int': 6115} |
| `hostPssKb` | {'int': 6115} |
| `kind` | {'str': 6115} |
| `memAvailableKb` | {'int': 6115} |
| `memTotalKb` | {'int': 6115} |
| `otherPssKb` | {'int': 6115} |
| `processes` | {'int': 6115} |
| `pssFallbackProcesses` | {'int': 6115} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
