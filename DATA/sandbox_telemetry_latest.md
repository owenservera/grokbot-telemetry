# sandbox_telemetry_parse — 2026-12-10 08:48:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3633709 lines=8045
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8029 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8029} |
| `chromeGpuPssKb` | {'int': 8029} |
| `chromeOtherPssKb` | {'int': 8029} |
| `chromeProcesses` | {'int': 8029} |
| `chromeProfiles` | {'int': 8029} |
| `chromeRendererMaxPssKb` | {'int': 8029} |
| `chromeRendererPssKb` | {'int': 8029} |
| `chromeRenderers` | {'int': 8029} |
| `chromeTabs` | {'int': 8029} |
| `chromeTabsProbedProfiles` | {'int': 8029} |
| `chromeUtilityPssKb` | {'int': 8029} |
| `desktopPssKb` | {'int': 8029} |
| `hostPssKb` | {'int': 8029} |
| `kind` | {'str': 8029} |
| `memAvailableKb` | {'int': 8029} |
| `memTotalKb` | {'int': 8029} |
| `otherPssKb` | {'int': 8029} |
| `processes` | {'int': 8029} |
| `pssFallbackProcesses` | {'int': 8029} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
