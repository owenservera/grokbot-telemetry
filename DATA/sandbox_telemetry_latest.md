# sandbox_telemetry_parse — 2026-12-09 13:29:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3242070 lines=7178
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7164 |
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
| `chromeBrowserPssKb` | {'int': 7164} |
| `chromeGpuPssKb` | {'int': 7164} |
| `chromeOtherPssKb` | {'int': 7164} |
| `chromeProcesses` | {'int': 7164} |
| `chromeProfiles` | {'int': 7164} |
| `chromeRendererMaxPssKb` | {'int': 7164} |
| `chromeRendererPssKb` | {'int': 7164} |
| `chromeRenderers` | {'int': 7164} |
| `chromeTabs` | {'int': 7164} |
| `chromeTabsProbedProfiles` | {'int': 7164} |
| `chromeUtilityPssKb` | {'int': 7164} |
| `desktopPssKb` | {'int': 7164} |
| `hostPssKb` | {'int': 7164} |
| `kind` | {'str': 7164} |
| `memAvailableKb` | {'int': 7164} |
| `memTotalKb` | {'int': 7164} |
| `otherPssKb` | {'int': 7164} |
| `processes` | {'int': 7164} |
| `pssFallbackProcesses` | {'int': 7164} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
