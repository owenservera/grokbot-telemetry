# sandbox_telemetry_parse — 2026-11-30 15:24:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1914182 lines=4237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4229 |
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
| `chromeBrowserPssKb` | {'int': 4229} |
| `chromeGpuPssKb` | {'int': 4229} |
| `chromeOtherPssKb` | {'int': 4229} |
| `chromeProcesses` | {'int': 4229} |
| `chromeProfiles` | {'int': 4229} |
| `chromeRendererMaxPssKb` | {'int': 4229} |
| `chromeRendererPssKb` | {'int': 4229} |
| `chromeRenderers` | {'int': 4229} |
| `chromeTabs` | {'int': 4229} |
| `chromeTabsProbedProfiles` | {'int': 4229} |
| `chromeUtilityPssKb` | {'int': 4229} |
| `desktopPssKb` | {'int': 4229} |
| `hostPssKb` | {'int': 4229} |
| `kind` | {'str': 4229} |
| `memAvailableKb` | {'int': 4229} |
| `memTotalKb` | {'int': 4229} |
| `otherPssKb` | {'int': 4229} |
| `processes` | {'int': 4229} |
| `pssFallbackProcesses` | {'int': 4229} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
