# sandbox_telemetry_parse — 2026-12-09 22:08:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3411118 lines=7553
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7537 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7537} |
| `chromeGpuPssKb` | {'int': 7537} |
| `chromeOtherPssKb` | {'int': 7537} |
| `chromeProcesses` | {'int': 7537} |
| `chromeProfiles` | {'int': 7537} |
| `chromeRendererMaxPssKb` | {'int': 7537} |
| `chromeRendererPssKb` | {'int': 7537} |
| `chromeRenderers` | {'int': 7537} |
| `chromeTabs` | {'int': 7537} |
| `chromeTabsProbedProfiles` | {'int': 7537} |
| `chromeUtilityPssKb` | {'int': 7537} |
| `desktopPssKb` | {'int': 7537} |
| `hostPssKb` | {'int': 7537} |
| `kind` | {'str': 7537} |
| `memAvailableKb` | {'int': 7537} |
| `memTotalKb` | {'int': 7537} |
| `otherPssKb` | {'int': 7537} |
| `processes` | {'int': 7537} |
| `pssFallbackProcesses` | {'int': 7537} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
