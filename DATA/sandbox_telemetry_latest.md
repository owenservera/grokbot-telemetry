# sandbox_telemetry_parse — 2026-12-09 13:50:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3249314 lines=7194
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7180 |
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
| `chromeBrowserPssKb` | {'int': 7180} |
| `chromeGpuPssKb` | {'int': 7180} |
| `chromeOtherPssKb` | {'int': 7180} |
| `chromeProcesses` | {'int': 7180} |
| `chromeProfiles` | {'int': 7180} |
| `chromeRendererMaxPssKb` | {'int': 7180} |
| `chromeRendererPssKb` | {'int': 7180} |
| `chromeRenderers` | {'int': 7180} |
| `chromeTabs` | {'int': 7180} |
| `chromeTabsProbedProfiles` | {'int': 7180} |
| `chromeUtilityPssKb` | {'int': 7180} |
| `desktopPssKb` | {'int': 7180} |
| `hostPssKb` | {'int': 7180} |
| `kind` | {'str': 7180} |
| `memAvailableKb` | {'int': 7180} |
| `memTotalKb` | {'int': 7180} |
| `otherPssKb` | {'int': 7180} |
| `processes` | {'int': 7180} |
| `pssFallbackProcesses` | {'int': 7180} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
