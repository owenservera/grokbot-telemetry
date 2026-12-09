# sandbox_telemetry_parse — 2026-12-10 00:46:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3461776 lines=7665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7649 |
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
| `chromeBrowserPssKb` | {'int': 7649} |
| `chromeGpuPssKb` | {'int': 7649} |
| `chromeOtherPssKb` | {'int': 7649} |
| `chromeProcesses` | {'int': 7649} |
| `chromeProfiles` | {'int': 7649} |
| `chromeRendererMaxPssKb` | {'int': 7649} |
| `chromeRendererPssKb` | {'int': 7649} |
| `chromeRenderers` | {'int': 7649} |
| `chromeTabs` | {'int': 7649} |
| `chromeTabsProbedProfiles` | {'int': 7649} |
| `chromeUtilityPssKb` | {'int': 7649} |
| `desktopPssKb` | {'int': 7649} |
| `hostPssKb` | {'int': 7649} |
| `kind` | {'str': 7649} |
| `memAvailableKb` | {'int': 7649} |
| `memTotalKb` | {'int': 7649} |
| `otherPssKb` | {'int': 7649} |
| `processes` | {'int': 7649} |
| `pssFallbackProcesses` | {'int': 7649} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
