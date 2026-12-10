# sandbox_telemetry_parse — 2026-12-10 08:32:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3627821 lines=8032
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8016 |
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
| `chromeBrowserPssKb` | {'int': 8016} |
| `chromeGpuPssKb` | {'int': 8016} |
| `chromeOtherPssKb` | {'int': 8016} |
| `chromeProcesses` | {'int': 8016} |
| `chromeProfiles` | {'int': 8016} |
| `chromeRendererMaxPssKb` | {'int': 8016} |
| `chromeRendererPssKb` | {'int': 8016} |
| `chromeRenderers` | {'int': 8016} |
| `chromeTabs` | {'int': 8016} |
| `chromeTabsProbedProfiles` | {'int': 8016} |
| `chromeUtilityPssKb` | {'int': 8016} |
| `desktopPssKb` | {'int': 8016} |
| `hostPssKb` | {'int': 8016} |
| `kind` | {'str': 8016} |
| `memAvailableKb` | {'int': 8016} |
| `memTotalKb` | {'int': 8016} |
| `otherPssKb` | {'int': 8016} |
| `processes` | {'int': 8016} |
| `pssFallbackProcesses` | {'int': 8016} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
