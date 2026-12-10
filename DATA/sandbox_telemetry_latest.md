# sandbox_telemetry_parse — 2026-12-10 17:05:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3800526 lines=8415
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8397 |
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
| `chromeBrowserPssKb` | {'int': 8397} |
| `chromeGpuPssKb` | {'int': 8397} |
| `chromeOtherPssKb` | {'int': 8397} |
| `chromeProcesses` | {'int': 8397} |
| `chromeProfiles` | {'int': 8397} |
| `chromeRendererMaxPssKb` | {'int': 8397} |
| `chromeRendererPssKb` | {'int': 8397} |
| `chromeRenderers` | {'int': 8397} |
| `chromeTabs` | {'int': 8397} |
| `chromeTabsProbedProfiles` | {'int': 8397} |
| `chromeUtilityPssKb` | {'int': 8397} |
| `desktopPssKb` | {'int': 8397} |
| `hostPssKb` | {'int': 8397} |
| `kind` | {'str': 8397} |
| `memAvailableKb` | {'int': 8397} |
| `memTotalKb` | {'int': 8397} |
| `otherPssKb` | {'int': 8397} |
| `processes` | {'int': 8397} |
| `pssFallbackProcesses` | {'int': 8397} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
