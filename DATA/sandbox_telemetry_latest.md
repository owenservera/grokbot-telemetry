# sandbox_telemetry_parse — 2026-12-01 06:04:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2193214 lines=4854
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4846 |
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
| `chromeBrowserPssKb` | {'int': 4846} |
| `chromeGpuPssKb` | {'int': 4846} |
| `chromeOtherPssKb` | {'int': 4846} |
| `chromeProcesses` | {'int': 4846} |
| `chromeProfiles` | {'int': 4846} |
| `chromeRendererMaxPssKb` | {'int': 4846} |
| `chromeRendererPssKb` | {'int': 4846} |
| `chromeRenderers` | {'int': 4846} |
| `chromeTabs` | {'int': 4846} |
| `chromeTabsProbedProfiles` | {'int': 4846} |
| `chromeUtilityPssKb` | {'int': 4846} |
| `desktopPssKb` | {'int': 4846} |
| `hostPssKb` | {'int': 4846} |
| `kind` | {'str': 4846} |
| `memAvailableKb` | {'int': 4846} |
| `memTotalKb` | {'int': 4846} |
| `otherPssKb` | {'int': 4846} |
| `processes` | {'int': 4846} |
| `pssFallbackProcesses` | {'int': 4846} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
