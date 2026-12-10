# sandbox_telemetry_parse — 2026-12-10 13:37:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3727461 lines=8252
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8236 |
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
| `chromeBrowserPssKb` | {'int': 8236} |
| `chromeGpuPssKb` | {'int': 8236} |
| `chromeOtherPssKb` | {'int': 8236} |
| `chromeProcesses` | {'int': 8236} |
| `chromeProfiles` | {'int': 8236} |
| `chromeRendererMaxPssKb` | {'int': 8236} |
| `chromeRendererPssKb` | {'int': 8236} |
| `chromeRenderers` | {'int': 8236} |
| `chromeTabs` | {'int': 8236} |
| `chromeTabsProbedProfiles` | {'int': 8236} |
| `chromeUtilityPssKb` | {'int': 8236} |
| `desktopPssKb` | {'int': 8236} |
| `hostPssKb` | {'int': 8236} |
| `kind` | {'str': 8236} |
| `memAvailableKb` | {'int': 8236} |
| `memTotalKb` | {'int': 8236} |
| `otherPssKb` | {'int': 8236} |
| `processes` | {'int': 8236} |
| `pssFallbackProcesses` | {'int': 8236} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
