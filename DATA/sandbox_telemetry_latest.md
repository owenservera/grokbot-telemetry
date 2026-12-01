# sandbox_telemetry_parse — 2026-12-02 00:44:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2539327 lines=5621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5611 |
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
| `chromeBrowserPssKb` | {'int': 5611} |
| `chromeGpuPssKb` | {'int': 5611} |
| `chromeOtherPssKb` | {'int': 5611} |
| `chromeProcesses` | {'int': 5611} |
| `chromeProfiles` | {'int': 5611} |
| `chromeRendererMaxPssKb` | {'int': 5611} |
| `chromeRendererPssKb` | {'int': 5611} |
| `chromeRenderers` | {'int': 5611} |
| `chromeTabs` | {'int': 5611} |
| `chromeTabsProbedProfiles` | {'int': 5611} |
| `chromeUtilityPssKb` | {'int': 5611} |
| `desktopPssKb` | {'int': 5611} |
| `hostPssKb` | {'int': 5611} |
| `kind` | {'str': 5611} |
| `memAvailableKb` | {'int': 5611} |
| `memTotalKb` | {'int': 5611} |
| `otherPssKb` | {'int': 5611} |
| `processes` | {'int': 5611} |
| `pssFallbackProcesses` | {'int': 5611} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
