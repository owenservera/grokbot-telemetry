# sandbox_telemetry_parse — 2026-12-09 01:59:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3015519 lines=6677
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6663 |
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
| `chromeBrowserPssKb` | {'int': 6663} |
| `chromeGpuPssKb` | {'int': 6663} |
| `chromeOtherPssKb` | {'int': 6663} |
| `chromeProcesses` | {'int': 6663} |
| `chromeProfiles` | {'int': 6663} |
| `chromeRendererMaxPssKb` | {'int': 6663} |
| `chromeRendererPssKb` | {'int': 6663} |
| `chromeRenderers` | {'int': 6663} |
| `chromeTabs` | {'int': 6663} |
| `chromeTabsProbedProfiles` | {'int': 6663} |
| `chromeUtilityPssKb` | {'int': 6663} |
| `desktopPssKb` | {'int': 6663} |
| `hostPssKb` | {'int': 6663} |
| `kind` | {'str': 6663} |
| `memAvailableKb` | {'int': 6663} |
| `memTotalKb` | {'int': 6663} |
| `otherPssKb` | {'int': 6663} |
| `processes` | {'int': 6663} |
| `pssFallbackProcesses` | {'int': 6663} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
