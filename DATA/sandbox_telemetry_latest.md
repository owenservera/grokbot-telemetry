# sandbox_telemetry_parse — 2026-12-02 14:00:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2795250 lines=6187
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6177 |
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
| `chromeBrowserPssKb` | {'int': 6177} |
| `chromeGpuPssKb` | {'int': 6177} |
| `chromeOtherPssKb` | {'int': 6177} |
| `chromeProcesses` | {'int': 6177} |
| `chromeProfiles` | {'int': 6177} |
| `chromeRendererMaxPssKb` | {'int': 6177} |
| `chromeRendererPssKb` | {'int': 6177} |
| `chromeRenderers` | {'int': 6177} |
| `chromeTabs` | {'int': 6177} |
| `chromeTabsProbedProfiles` | {'int': 6177} |
| `chromeUtilityPssKb` | {'int': 6177} |
| `desktopPssKb` | {'int': 6177} |
| `hostPssKb` | {'int': 6177} |
| `kind` | {'str': 6177} |
| `memAvailableKb` | {'int': 6177} |
| `memTotalKb` | {'int': 6177} |
| `otherPssKb` | {'int': 6177} |
| `processes` | {'int': 6177} |
| `pssFallbackProcesses` | {'int': 6177} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
