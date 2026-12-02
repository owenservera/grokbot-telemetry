# sandbox_telemetry_parse — 2026-12-02 13:26:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2785302 lines=6165
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6155 |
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
| `chromeBrowserPssKb` | {'int': 6155} |
| `chromeGpuPssKb` | {'int': 6155} |
| `chromeOtherPssKb` | {'int': 6155} |
| `chromeProcesses` | {'int': 6155} |
| `chromeProfiles` | {'int': 6155} |
| `chromeRendererMaxPssKb` | {'int': 6155} |
| `chromeRendererPssKb` | {'int': 6155} |
| `chromeRenderers` | {'int': 6155} |
| `chromeTabs` | {'int': 6155} |
| `chromeTabsProbedProfiles` | {'int': 6155} |
| `chromeUtilityPssKb` | {'int': 6155} |
| `desktopPssKb` | {'int': 6155} |
| `hostPssKb` | {'int': 6155} |
| `kind` | {'str': 6155} |
| `memAvailableKb` | {'int': 6155} |
| `memTotalKb` | {'int': 6155} |
| `otherPssKb` | {'int': 6155} |
| `processes` | {'int': 6155} |
| `pssFallbackProcesses` | {'int': 6155} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
