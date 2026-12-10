# sandbox_telemetry_parse — 2026-12-10 18:51:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3834944 lines=8491
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8473 |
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
| `chromeBrowserPssKb` | {'int': 8473} |
| `chromeGpuPssKb` | {'int': 8473} |
| `chromeOtherPssKb` | {'int': 8473} |
| `chromeProcesses` | {'int': 8473} |
| `chromeProfiles` | {'int': 8473} |
| `chromeRendererMaxPssKb` | {'int': 8473} |
| `chromeRendererPssKb` | {'int': 8473} |
| `chromeRenderers` | {'int': 8473} |
| `chromeTabs` | {'int': 8473} |
| `chromeTabsProbedProfiles` | {'int': 8473} |
| `chromeUtilityPssKb` | {'int': 8473} |
| `desktopPssKb` | {'int': 8473} |
| `hostPssKb` | {'int': 8473} |
| `kind` | {'str': 8473} |
| `memAvailableKb` | {'int': 8473} |
| `memTotalKb` | {'int': 8473} |
| `otherPssKb` | {'int': 8473} |
| `processes` | {'int': 8473} |
| `pssFallbackProcesses` | {'int': 8473} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
