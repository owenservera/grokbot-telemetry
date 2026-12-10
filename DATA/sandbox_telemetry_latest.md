# sandbox_telemetry_parse — 2026-12-10 17:57:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3815921 lines=8449
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8431 |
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
| `chromeBrowserPssKb` | {'int': 8431} |
| `chromeGpuPssKb` | {'int': 8431} |
| `chromeOtherPssKb` | {'int': 8431} |
| `chromeProcesses` | {'int': 8431} |
| `chromeProfiles` | {'int': 8431} |
| `chromeRendererMaxPssKb` | {'int': 8431} |
| `chromeRendererPssKb` | {'int': 8431} |
| `chromeRenderers` | {'int': 8431} |
| `chromeTabs` | {'int': 8431} |
| `chromeTabsProbedProfiles` | {'int': 8431} |
| `chromeUtilityPssKb` | {'int': 8431} |
| `desktopPssKb` | {'int': 8431} |
| `hostPssKb` | {'int': 8431} |
| `kind` | {'str': 8431} |
| `memAvailableKb` | {'int': 8431} |
| `memTotalKb` | {'int': 8431} |
| `otherPssKb` | {'int': 8431} |
| `processes` | {'int': 8431} |
| `pssFallbackProcesses` | {'int': 8431} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
