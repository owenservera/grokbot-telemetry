# sandbox_telemetry_parse — 2026-11-29 13:04:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1401000 lines=3103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3095 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3095} |
| `chromeGpuPssKb` | {'int': 3095} |
| `chromeOtherPssKb` | {'int': 3095} |
| `chromeProcesses` | {'int': 3095} |
| `chromeProfiles` | {'int': 3095} |
| `chromeRendererMaxPssKb` | {'int': 3095} |
| `chromeRendererPssKb` | {'int': 3095} |
| `chromeRenderers` | {'int': 3095} |
| `chromeTabs` | {'int': 3095} |
| `chromeTabsProbedProfiles` | {'int': 3095} |
| `chromeUtilityPssKb` | {'int': 3095} |
| `desktopPssKb` | {'int': 3095} |
| `hostPssKb` | {'int': 3095} |
| `kind` | {'str': 3095} |
| `memAvailableKb` | {'int': 3095} |
| `memTotalKb` | {'int': 3095} |
| `otherPssKb` | {'int': 3095} |
| `processes` | {'int': 3095} |
| `pssFallbackProcesses` | {'int': 3095} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
