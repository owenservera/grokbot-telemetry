# sandbox_telemetry_parse — 2026-12-09 01:11:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2998789 lines=6640
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6626 |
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
| `chromeBrowserPssKb` | {'int': 6626} |
| `chromeGpuPssKb` | {'int': 6626} |
| `chromeOtherPssKb` | {'int': 6626} |
| `chromeProcesses` | {'int': 6626} |
| `chromeProfiles` | {'int': 6626} |
| `chromeRendererMaxPssKb` | {'int': 6626} |
| `chromeRendererPssKb` | {'int': 6626} |
| `chromeRenderers` | {'int': 6626} |
| `chromeTabs` | {'int': 6626} |
| `chromeTabsProbedProfiles` | {'int': 6626} |
| `chromeUtilityPssKb` | {'int': 6626} |
| `desktopPssKb` | {'int': 6626} |
| `hostPssKb` | {'int': 6626} |
| `kind` | {'str': 6626} |
| `memAvailableKb` | {'int': 6626} |
| `memTotalKb` | {'int': 6626} |
| `otherPssKb` | {'int': 6626} |
| `processes` | {'int': 6626} |
| `pssFallbackProcesses` | {'int': 6626} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
