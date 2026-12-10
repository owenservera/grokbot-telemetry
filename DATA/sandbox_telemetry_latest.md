# sandbox_telemetry_parse — 2026-12-10 20:10:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3863930 lines=8555
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8537 |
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
| `chromeBrowserPssKb` | {'int': 8537} |
| `chromeGpuPssKb` | {'int': 8537} |
| `chromeOtherPssKb` | {'int': 8537} |
| `chromeProcesses` | {'int': 8537} |
| `chromeProfiles` | {'int': 8537} |
| `chromeRendererMaxPssKb` | {'int': 8537} |
| `chromeRendererPssKb` | {'int': 8537} |
| `chromeRenderers` | {'int': 8537} |
| `chromeTabs` | {'int': 8537} |
| `chromeTabsProbedProfiles` | {'int': 8537} |
| `chromeUtilityPssKb` | {'int': 8537} |
| `desktopPssKb` | {'int': 8537} |
| `hostPssKb` | {'int': 8537} |
| `kind` | {'str': 8537} |
| `memAvailableKb` | {'int': 8537} |
| `memTotalKb` | {'int': 8537} |
| `otherPssKb` | {'int': 8537} |
| `processes` | {'int': 8537} |
| `pssFallbackProcesses` | {'int': 8537} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
