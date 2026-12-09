# sandbox_telemetry_parse — 2026-12-09 15:18:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3276454 lines=7254
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7240 |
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
| `chromeBrowserPssKb` | {'int': 7240} |
| `chromeGpuPssKb` | {'int': 7240} |
| `chromeOtherPssKb` | {'int': 7240} |
| `chromeProcesses` | {'int': 7240} |
| `chromeProfiles` | {'int': 7240} |
| `chromeRendererMaxPssKb` | {'int': 7240} |
| `chromeRendererPssKb` | {'int': 7240} |
| `chromeRenderers` | {'int': 7240} |
| `chromeTabs` | {'int': 7240} |
| `chromeTabsProbedProfiles` | {'int': 7240} |
| `chromeUtilityPssKb` | {'int': 7240} |
| `desktopPssKb` | {'int': 7240} |
| `hostPssKb` | {'int': 7240} |
| `kind` | {'str': 7240} |
| `memAvailableKb` | {'int': 7240} |
| `memTotalKb` | {'int': 7240} |
| `otherPssKb` | {'int': 7240} |
| `processes` | {'int': 7240} |
| `pssFallbackProcesses` | {'int': 7240} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
