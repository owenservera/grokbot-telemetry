# sandbox_telemetry_parse — 2026-12-01 20:34:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2463347 lines=5453
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5443 |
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
| `chromeBrowserPssKb` | {'int': 5443} |
| `chromeGpuPssKb` | {'int': 5443} |
| `chromeOtherPssKb` | {'int': 5443} |
| `chromeProcesses` | {'int': 5443} |
| `chromeProfiles` | {'int': 5443} |
| `chromeRendererMaxPssKb` | {'int': 5443} |
| `chromeRendererPssKb` | {'int': 5443} |
| `chromeRenderers` | {'int': 5443} |
| `chromeTabs` | {'int': 5443} |
| `chromeTabsProbedProfiles` | {'int': 5443} |
| `chromeUtilityPssKb` | {'int': 5443} |
| `desktopPssKb` | {'int': 5443} |
| `hostPssKb` | {'int': 5443} |
| `kind` | {'str': 5443} |
| `memAvailableKb` | {'int': 5443} |
| `memTotalKb` | {'int': 5443} |
| `otherPssKb` | {'int': 5443} |
| `processes` | {'int': 5443} |
| `pssFallbackProcesses` | {'int': 5443} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
