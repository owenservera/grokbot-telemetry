# sandbox_telemetry_parse — 2026-12-10 03:27:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3518760 lines=7791
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7775 |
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
| `chromeBrowserPssKb` | {'int': 7775} |
| `chromeGpuPssKb` | {'int': 7775} |
| `chromeOtherPssKb` | {'int': 7775} |
| `chromeProcesses` | {'int': 7775} |
| `chromeProfiles` | {'int': 7775} |
| `chromeRendererMaxPssKb` | {'int': 7775} |
| `chromeRendererPssKb` | {'int': 7775} |
| `chromeRenderers` | {'int': 7775} |
| `chromeTabs` | {'int': 7775} |
| `chromeTabsProbedProfiles` | {'int': 7775} |
| `chromeUtilityPssKb` | {'int': 7775} |
| `desktopPssKb` | {'int': 7775} |
| `hostPssKb` | {'int': 7775} |
| `kind` | {'str': 7775} |
| `memAvailableKb` | {'int': 7775} |
| `memTotalKb` | {'int': 7775} |
| `otherPssKb` | {'int': 7775} |
| `processes` | {'int': 7775} |
| `pssFallbackProcesses` | {'int': 7775} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
