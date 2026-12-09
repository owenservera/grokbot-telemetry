# sandbox_telemetry_parse — 2026-12-09 04:42:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3065705 lines=6788
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6774 |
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
| `chromeBrowserPssKb` | {'int': 6774} |
| `chromeGpuPssKb` | {'int': 6774} |
| `chromeOtherPssKb` | {'int': 6774} |
| `chromeProcesses` | {'int': 6774} |
| `chromeProfiles` | {'int': 6774} |
| `chromeRendererMaxPssKb` | {'int': 6774} |
| `chromeRendererPssKb` | {'int': 6774} |
| `chromeRenderers` | {'int': 6774} |
| `chromeTabs` | {'int': 6774} |
| `chromeTabsProbedProfiles` | {'int': 6774} |
| `chromeUtilityPssKb` | {'int': 6774} |
| `desktopPssKb` | {'int': 6774} |
| `hostPssKb` | {'int': 6774} |
| `kind` | {'str': 6774} |
| `memAvailableKb` | {'int': 6774} |
| `memTotalKb` | {'int': 6774} |
| `otherPssKb` | {'int': 6774} |
| `processes` | {'int': 6774} |
| `pssFallbackProcesses` | {'int': 6774} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
