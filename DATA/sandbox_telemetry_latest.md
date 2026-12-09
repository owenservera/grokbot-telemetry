# sandbox_telemetry_parse — 2026-12-09 11:44:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3205890 lines=7098
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7084 |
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
| `chromeBrowserPssKb` | {'int': 7084} |
| `chromeGpuPssKb` | {'int': 7084} |
| `chromeOtherPssKb` | {'int': 7084} |
| `chromeProcesses` | {'int': 7084} |
| `chromeProfiles` | {'int': 7084} |
| `chromeRendererMaxPssKb` | {'int': 7084} |
| `chromeRendererPssKb` | {'int': 7084} |
| `chromeRenderers` | {'int': 7084} |
| `chromeTabs` | {'int': 7084} |
| `chromeTabsProbedProfiles` | {'int': 7084} |
| `chromeUtilityPssKb` | {'int': 7084} |
| `desktopPssKb` | {'int': 7084} |
| `hostPssKb` | {'int': 7084} |
| `kind` | {'str': 7084} |
| `memAvailableKb` | {'int': 7084} |
| `memTotalKb` | {'int': 7084} |
| `otherPssKb` | {'int': 7084} |
| `processes` | {'int': 7084} |
| `pssFallbackProcesses` | {'int': 7084} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
