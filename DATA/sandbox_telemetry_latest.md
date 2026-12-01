# sandbox_telemetry_parse — 2026-12-01 05:03:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2177394 lines=4819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4811 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4811} |
| `chromeGpuPssKb` | {'int': 4811} |
| `chromeOtherPssKb` | {'int': 4811} |
| `chromeProcesses` | {'int': 4811} |
| `chromeProfiles` | {'int': 4811} |
| `chromeRendererMaxPssKb` | {'int': 4811} |
| `chromeRendererPssKb` | {'int': 4811} |
| `chromeRenderers` | {'int': 4811} |
| `chromeTabs` | {'int': 4811} |
| `chromeTabsProbedProfiles` | {'int': 4811} |
| `chromeUtilityPssKb` | {'int': 4811} |
| `desktopPssKb` | {'int': 4811} |
| `hostPssKb` | {'int': 4811} |
| `kind` | {'str': 4811} |
| `memAvailableKb` | {'int': 4811} |
| `memTotalKb` | {'int': 4811} |
| `otherPssKb` | {'int': 4811} |
| `processes` | {'int': 4811} |
| `pssFallbackProcesses` | {'int': 4811} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
