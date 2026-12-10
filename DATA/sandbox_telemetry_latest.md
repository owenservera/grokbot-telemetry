# sandbox_telemetry_parse — 2026-12-10 17:15:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3803242 lines=8421
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8403 |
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
| `chromeBrowserPssKb` | {'int': 8403} |
| `chromeGpuPssKb` | {'int': 8403} |
| `chromeOtherPssKb` | {'int': 8403} |
| `chromeProcesses` | {'int': 8403} |
| `chromeProfiles` | {'int': 8403} |
| `chromeRendererMaxPssKb` | {'int': 8403} |
| `chromeRendererPssKb` | {'int': 8403} |
| `chromeRenderers` | {'int': 8403} |
| `chromeTabs` | {'int': 8403} |
| `chromeTabsProbedProfiles` | {'int': 8403} |
| `chromeUtilityPssKb` | {'int': 8403} |
| `desktopPssKb` | {'int': 8403} |
| `hostPssKb` | {'int': 8403} |
| `kind` | {'str': 8403} |
| `memAvailableKb` | {'int': 8403} |
| `memTotalKb` | {'int': 8403} |
| `otherPssKb` | {'int': 8403} |
| `processes` | {'int': 8403} |
| `pssFallbackProcesses` | {'int': 8403} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
