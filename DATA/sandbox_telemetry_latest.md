# sandbox_telemetry_parse — 2026-12-11 01:33:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3972178 lines=8794
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8776 |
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
| `chromeBrowserPssKb` | {'int': 8776} |
| `chromeGpuPssKb` | {'int': 8776} |
| `chromeOtherPssKb` | {'int': 8776} |
| `chromeProcesses` | {'int': 8776} |
| `chromeProfiles` | {'int': 8776} |
| `chromeRendererMaxPssKb` | {'int': 8776} |
| `chromeRendererPssKb` | {'int': 8776} |
| `chromeRenderers` | {'int': 8776} |
| `chromeTabs` | {'int': 8776} |
| `chromeTabsProbedProfiles` | {'int': 8776} |
| `chromeUtilityPssKb` | {'int': 8776} |
| `desktopPssKb` | {'int': 8776} |
| `hostPssKb` | {'int': 8776} |
| `kind` | {'str': 8776} |
| `memAvailableKb` | {'int': 8776} |
| `memTotalKb` | {'int': 8776} |
| `otherPssKb` | {'int': 8776} |
| `processes` | {'int': 8776} |
| `pssFallbackProcesses` | {'int': 8776} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
