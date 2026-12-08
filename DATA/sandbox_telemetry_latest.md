# sandbox_telemetry_parse — 2026-12-08 03:16:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2559313 lines=5667
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5655 |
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
| `chromeBrowserPssKb` | {'int': 5655} |
| `chromeGpuPssKb` | {'int': 5655} |
| `chromeOtherPssKb` | {'int': 5655} |
| `chromeProcesses` | {'int': 5655} |
| `chromeProfiles` | {'int': 5655} |
| `chromeRendererMaxPssKb` | {'int': 5655} |
| `chromeRendererPssKb` | {'int': 5655} |
| `chromeRenderers` | {'int': 5655} |
| `chromeTabs` | {'int': 5655} |
| `chromeTabsProbedProfiles` | {'int': 5655} |
| `chromeUtilityPssKb` | {'int': 5655} |
| `desktopPssKb` | {'int': 5655} |
| `hostPssKb` | {'int': 5655} |
| `kind` | {'str': 5655} |
| `memAvailableKb` | {'int': 5655} |
| `memTotalKb` | {'int': 5655} |
| `otherPssKb` | {'int': 5655} |
| `processes` | {'int': 5655} |
| `pssFallbackProcesses` | {'int': 5655} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
