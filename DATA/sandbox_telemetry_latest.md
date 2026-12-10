# sandbox_telemetry_parse — 2026-12-10 05:14:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3559015 lines=7880
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7864 |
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
| `chromeBrowserPssKb` | {'int': 7864} |
| `chromeGpuPssKb` | {'int': 7864} |
| `chromeOtherPssKb` | {'int': 7864} |
| `chromeProcesses` | {'int': 7864} |
| `chromeProfiles` | {'int': 7864} |
| `chromeRendererMaxPssKb` | {'int': 7864} |
| `chromeRendererPssKb` | {'int': 7864} |
| `chromeRenderers` | {'int': 7864} |
| `chromeTabs` | {'int': 7864} |
| `chromeTabsProbedProfiles` | {'int': 7864} |
| `chromeUtilityPssKb` | {'int': 7864} |
| `desktopPssKb` | {'int': 7864} |
| `hostPssKb` | {'int': 7864} |
| `kind` | {'str': 7864} |
| `memAvailableKb` | {'int': 7864} |
| `memTotalKb` | {'int': 7864} |
| `otherPssKb` | {'int': 7864} |
| `processes` | {'int': 7864} |
| `pssFallbackProcesses` | {'int': 7864} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
