# sandbox_telemetry_parse — 2026-12-10 20:27:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3870269 lines=8569
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8551 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8551} |
| `chromeGpuPssKb` | {'int': 8551} |
| `chromeOtherPssKb` | {'int': 8551} |
| `chromeProcesses` | {'int': 8551} |
| `chromeProfiles` | {'int': 8551} |
| `chromeRendererMaxPssKb` | {'int': 8551} |
| `chromeRendererPssKb` | {'int': 8551} |
| `chromeRenderers` | {'int': 8551} |
| `chromeTabs` | {'int': 8551} |
| `chromeTabsProbedProfiles` | {'int': 8551} |
| `chromeUtilityPssKb` | {'int': 8551} |
| `desktopPssKb` | {'int': 8551} |
| `hostPssKb` | {'int': 8551} |
| `kind` | {'str': 8551} |
| `memAvailableKb` | {'int': 8551} |
| `memTotalKb` | {'int': 8551} |
| `otherPssKb` | {'int': 8551} |
| `processes` | {'int': 8551} |
| `pssFallbackProcesses` | {'int': 8551} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
