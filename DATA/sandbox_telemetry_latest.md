# sandbox_telemetry_parse — 2026-12-02 05:40:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2634714 lines=5832
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5822 |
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
| `chromeBrowserPssKb` | {'int': 5822} |
| `chromeGpuPssKb` | {'int': 5822} |
| `chromeOtherPssKb` | {'int': 5822} |
| `chromeProcesses` | {'int': 5822} |
| `chromeProfiles` | {'int': 5822} |
| `chromeRendererMaxPssKb` | {'int': 5822} |
| `chromeRendererPssKb` | {'int': 5822} |
| `chromeRenderers` | {'int': 5822} |
| `chromeTabs` | {'int': 5822} |
| `chromeTabsProbedProfiles` | {'int': 5822} |
| `chromeUtilityPssKb` | {'int': 5822} |
| `desktopPssKb` | {'int': 5822} |
| `hostPssKb` | {'int': 5822} |
| `kind` | {'str': 5822} |
| `memAvailableKb` | {'int': 5822} |
| `memTotalKb` | {'int': 5822} |
| `otherPssKb` | {'int': 5822} |
| `processes` | {'int': 5822} |
| `pssFallbackProcesses` | {'int': 5822} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
