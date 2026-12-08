# sandbox_telemetry_parse — 2026-12-08 12:40:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2758404 lines=6107
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6095 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6095} |
| `chromeGpuPssKb` | {'int': 6095} |
| `chromeOtherPssKb` | {'int': 6095} |
| `chromeProcesses` | {'int': 6095} |
| `chromeProfiles` | {'int': 6095} |
| `chromeRendererMaxPssKb` | {'int': 6095} |
| `chromeRendererPssKb` | {'int': 6095} |
| `chromeRenderers` | {'int': 6095} |
| `chromeTabs` | {'int': 6095} |
| `chromeTabsProbedProfiles` | {'int': 6095} |
| `chromeUtilityPssKb` | {'int': 6095} |
| `desktopPssKb` | {'int': 6095} |
| `hostPssKb` | {'int': 6095} |
| `kind` | {'str': 6095} |
| `memAvailableKb` | {'int': 6095} |
| `memTotalKb` | {'int': 6095} |
| `otherPssKb` | {'int': 6095} |
| `processes` | {'int': 6095} |
| `pssFallbackProcesses` | {'int': 6095} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
