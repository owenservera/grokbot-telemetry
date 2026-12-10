# sandbox_telemetry_parse — 2026-12-10 05:16:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3560371 lines=7883
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7867 |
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
| `chromeBrowserPssKb` | {'int': 7867} |
| `chromeGpuPssKb` | {'int': 7867} |
| `chromeOtherPssKb` | {'int': 7867} |
| `chromeProcesses` | {'int': 7867} |
| `chromeProfiles` | {'int': 7867} |
| `chromeRendererMaxPssKb` | {'int': 7867} |
| `chromeRendererPssKb` | {'int': 7867} |
| `chromeRenderers` | {'int': 7867} |
| `chromeTabs` | {'int': 7867} |
| `chromeTabsProbedProfiles` | {'int': 7867} |
| `chromeUtilityPssKb` | {'int': 7867} |
| `desktopPssKb` | {'int': 7867} |
| `hostPssKb` | {'int': 7867} |
| `kind` | {'str': 7867} |
| `memAvailableKb` | {'int': 7867} |
| `memTotalKb` | {'int': 7867} |
| `otherPssKb` | {'int': 7867} |
| `processes` | {'int': 7867} |
| `pssFallbackProcesses` | {'int': 7867} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
