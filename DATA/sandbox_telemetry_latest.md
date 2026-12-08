# sandbox_telemetry_parse — 2026-12-08 19:04:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2875743 lines=6368
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6354 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6354} |
| `chromeGpuPssKb` | {'int': 6354} |
| `chromeOtherPssKb` | {'int': 6354} |
| `chromeProcesses` | {'int': 6354} |
| `chromeProfiles` | {'int': 6354} |
| `chromeRendererMaxPssKb` | {'int': 6354} |
| `chromeRendererPssKb` | {'int': 6354} |
| `chromeRenderers` | {'int': 6354} |
| `chromeTabs` | {'int': 6354} |
| `chromeTabsProbedProfiles` | {'int': 6354} |
| `chromeUtilityPssKb` | {'int': 6354} |
| `desktopPssKb` | {'int': 6354} |
| `hostPssKb` | {'int': 6354} |
| `kind` | {'str': 6354} |
| `memAvailableKb` | {'int': 6354} |
| `memTotalKb` | {'int': 6354} |
| `otherPssKb` | {'int': 6354} |
| `processes` | {'int': 6354} |
| `pssFallbackProcesses` | {'int': 6354} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
