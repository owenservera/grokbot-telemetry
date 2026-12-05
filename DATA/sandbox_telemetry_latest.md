# sandbox_telemetry_parse — 2026-12-05 13:16:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1331452 lines=2954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2942 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2942} |
| `chromeGpuPssKb` | {'int': 2942} |
| `chromeOtherPssKb` | {'int': 2942} |
| `chromeProcesses` | {'int': 2942} |
| `chromeProfiles` | {'int': 2942} |
| `chromeRendererMaxPssKb` | {'int': 2942} |
| `chromeRendererPssKb` | {'int': 2942} |
| `chromeRenderers` | {'int': 2942} |
| `chromeTabs` | {'int': 2942} |
| `chromeTabsProbedProfiles` | {'int': 2942} |
| `chromeUtilityPssKb` | {'int': 2942} |
| `desktopPssKb` | {'int': 2942} |
| `hostPssKb` | {'int': 2942} |
| `kind` | {'str': 2942} |
| `memAvailableKb` | {'int': 2942} |
| `memTotalKb` | {'int': 2942} |
| `otherPssKb` | {'int': 2942} |
| `processes` | {'int': 2942} |
| `pssFallbackProcesses` | {'int': 2942} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
