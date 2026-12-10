# sandbox_telemetry_parse — 2026-12-10 16:37:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3792376 lines=8397
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8379 |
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
| `chromeBrowserPssKb` | {'int': 8379} |
| `chromeGpuPssKb` | {'int': 8379} |
| `chromeOtherPssKb` | {'int': 8379} |
| `chromeProcesses` | {'int': 8379} |
| `chromeProfiles` | {'int': 8379} |
| `chromeRendererMaxPssKb` | {'int': 8379} |
| `chromeRendererPssKb` | {'int': 8379} |
| `chromeRenderers` | {'int': 8379} |
| `chromeTabs` | {'int': 8379} |
| `chromeTabsProbedProfiles` | {'int': 8379} |
| `chromeUtilityPssKb` | {'int': 8379} |
| `desktopPssKb` | {'int': 8379} |
| `hostPssKb` | {'int': 8379} |
| `kind` | {'str': 8379} |
| `memAvailableKb` | {'int': 8379} |
| `memTotalKb` | {'int': 8379} |
| `otherPssKb` | {'int': 8379} |
| `processes` | {'int': 8379} |
| `pssFallbackProcesses` | {'int': 8379} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
