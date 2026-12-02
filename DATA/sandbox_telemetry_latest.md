# sandbox_telemetry_parse — 2026-12-02 08:33:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2691698 lines=5958
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5948 |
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
| `chromeBrowserPssKb` | {'int': 5948} |
| `chromeGpuPssKb` | {'int': 5948} |
| `chromeOtherPssKb` | {'int': 5948} |
| `chromeProcesses` | {'int': 5948} |
| `chromeProfiles` | {'int': 5948} |
| `chromeRendererMaxPssKb` | {'int': 5948} |
| `chromeRendererPssKb` | {'int': 5948} |
| `chromeRenderers` | {'int': 5948} |
| `chromeTabs` | {'int': 5948} |
| `chromeTabsProbedProfiles` | {'int': 5948} |
| `chromeUtilityPssKb` | {'int': 5948} |
| `desktopPssKb` | {'int': 5948} |
| `hostPssKb` | {'int': 5948} |
| `kind` | {'str': 5948} |
| `memAvailableKb` | {'int': 5948} |
| `memTotalKb` | {'int': 5948} |
| `otherPssKb` | {'int': 5948} |
| `processes` | {'int': 5948} |
| `pssFallbackProcesses` | {'int': 5948} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
