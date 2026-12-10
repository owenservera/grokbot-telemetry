# sandbox_telemetry_parse — 2026-12-10 01:44:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3480769 lines=7707
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7691 |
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
| `chromeBrowserPssKb` | {'int': 7691} |
| `chromeGpuPssKb` | {'int': 7691} |
| `chromeOtherPssKb` | {'int': 7691} |
| `chromeProcesses` | {'int': 7691} |
| `chromeProfiles` | {'int': 7691} |
| `chromeRendererMaxPssKb` | {'int': 7691} |
| `chromeRendererPssKb` | {'int': 7691} |
| `chromeRenderers` | {'int': 7691} |
| `chromeTabs` | {'int': 7691} |
| `chromeTabsProbedProfiles` | {'int': 7691} |
| `chromeUtilityPssKb` | {'int': 7691} |
| `desktopPssKb` | {'int': 7691} |
| `hostPssKb` | {'int': 7691} |
| `kind` | {'str': 7691} |
| `memAvailableKb` | {'int': 7691} |
| `memTotalKb` | {'int': 7691} |
| `otherPssKb` | {'int': 7691} |
| `processes` | {'int': 7691} |
| `pssFallbackProcesses` | {'int': 7691} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
