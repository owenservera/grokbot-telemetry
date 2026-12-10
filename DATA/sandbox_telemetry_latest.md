# sandbox_telemetry_parse — 2026-12-10 19:22:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3846265 lines=8516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8498 |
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
| `chromeBrowserPssKb` | {'int': 8498} |
| `chromeGpuPssKb` | {'int': 8498} |
| `chromeOtherPssKb` | {'int': 8498} |
| `chromeProcesses` | {'int': 8498} |
| `chromeProfiles` | {'int': 8498} |
| `chromeRendererMaxPssKb` | {'int': 8498} |
| `chromeRendererPssKb` | {'int': 8498} |
| `chromeRenderers` | {'int': 8498} |
| `chromeTabs` | {'int': 8498} |
| `chromeTabsProbedProfiles` | {'int': 8498} |
| `chromeUtilityPssKb` | {'int': 8498} |
| `desktopPssKb` | {'int': 8498} |
| `hostPssKb` | {'int': 8498} |
| `kind` | {'str': 8498} |
| `memAvailableKb` | {'int': 8498} |
| `memTotalKb` | {'int': 8498} |
| `otherPssKb` | {'int': 8498} |
| `processes` | {'int': 8498} |
| `pssFallbackProcesses` | {'int': 8498} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
