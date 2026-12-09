# sandbox_telemetry_parse — 2026-12-09 13:45:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3247049 lines=7189
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7175 |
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
| `chromeBrowserPssKb` | {'int': 7175} |
| `chromeGpuPssKb` | {'int': 7175} |
| `chromeOtherPssKb` | {'int': 7175} |
| `chromeProcesses` | {'int': 7175} |
| `chromeProfiles` | {'int': 7175} |
| `chromeRendererMaxPssKb` | {'int': 7175} |
| `chromeRendererPssKb` | {'int': 7175} |
| `chromeRenderers` | {'int': 7175} |
| `chromeTabs` | {'int': 7175} |
| `chromeTabsProbedProfiles` | {'int': 7175} |
| `chromeUtilityPssKb` | {'int': 7175} |
| `desktopPssKb` | {'int': 7175} |
| `hostPssKb` | {'int': 7175} |
| `kind` | {'str': 7175} |
| `memAvailableKb` | {'int': 7175} |
| `memTotalKb` | {'int': 7175} |
| `otherPssKb` | {'int': 7175} |
| `processes` | {'int': 7175} |
| `pssFallbackProcesses` | {'int': 7175} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
