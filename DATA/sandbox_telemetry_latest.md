# sandbox_telemetry_parse — 2026-12-01 22:43:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2498610 lines=5531
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5521 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5521} |
| `chromeGpuPssKb` | {'int': 5521} |
| `chromeOtherPssKb` | {'int': 5521} |
| `chromeProcesses` | {'int': 5521} |
| `chromeProfiles` | {'int': 5521} |
| `chromeRendererMaxPssKb` | {'int': 5521} |
| `chromeRendererPssKb` | {'int': 5521} |
| `chromeRenderers` | {'int': 5521} |
| `chromeTabs` | {'int': 5521} |
| `chromeTabsProbedProfiles` | {'int': 5521} |
| `chromeUtilityPssKb` | {'int': 5521} |
| `desktopPssKb` | {'int': 5521} |
| `hostPssKb` | {'int': 5521} |
| `kind` | {'str': 5521} |
| `memAvailableKb` | {'int': 5521} |
| `memTotalKb` | {'int': 5521} |
| `otherPssKb` | {'int': 5521} |
| `processes` | {'int': 5521} |
| `pssFallbackProcesses` | {'int': 5521} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
