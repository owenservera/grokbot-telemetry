# sandbox_telemetry_parse — 2026-12-07 21:04:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2423018 lines=5366
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5354 |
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
| `chromeBrowserPssKb` | {'int': 5354} |
| `chromeGpuPssKb` | {'int': 5354} |
| `chromeOtherPssKb` | {'int': 5354} |
| `chromeProcesses` | {'int': 5354} |
| `chromeProfiles` | {'int': 5354} |
| `chromeRendererMaxPssKb` | {'int': 5354} |
| `chromeRendererPssKb` | {'int': 5354} |
| `chromeRenderers` | {'int': 5354} |
| `chromeTabs` | {'int': 5354} |
| `chromeTabsProbedProfiles` | {'int': 5354} |
| `chromeUtilityPssKb` | {'int': 5354} |
| `desktopPssKb` | {'int': 5354} |
| `hostPssKb` | {'int': 5354} |
| `kind` | {'str': 5354} |
| `memAvailableKb` | {'int': 5354} |
| `memTotalKb` | {'int': 5354} |
| `otherPssKb` | {'int': 5354} |
| `processes` | {'int': 5354} |
| `pssFallbackProcesses` | {'int': 5354} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
