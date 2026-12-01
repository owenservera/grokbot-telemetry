# sandbox_telemetry_parse — 2026-12-01 09:01:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2243848 lines=4966
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4958 |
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
| `chromeBrowserPssKb` | {'int': 4958} |
| `chromeGpuPssKb` | {'int': 4958} |
| `chromeOtherPssKb` | {'int': 4958} |
| `chromeProcesses` | {'int': 4958} |
| `chromeProfiles` | {'int': 4958} |
| `chromeRendererMaxPssKb` | {'int': 4958} |
| `chromeRendererPssKb` | {'int': 4958} |
| `chromeRenderers` | {'int': 4958} |
| `chromeTabs` | {'int': 4958} |
| `chromeTabsProbedProfiles` | {'int': 4958} |
| `chromeUtilityPssKb` | {'int': 4958} |
| `desktopPssKb` | {'int': 4958} |
| `hostPssKb` | {'int': 4958} |
| `kind` | {'str': 4958} |
| `memAvailableKb` | {'int': 4958} |
| `memTotalKb` | {'int': 4958} |
| `otherPssKb` | {'int': 4958} |
| `processes` | {'int': 4958} |
| `pssFallbackProcesses` | {'int': 4958} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
