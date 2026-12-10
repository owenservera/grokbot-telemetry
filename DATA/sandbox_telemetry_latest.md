# sandbox_telemetry_parse — 2026-12-10 01:46:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3482125 lines=7710
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7694 |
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
| `chromeBrowserPssKb` | {'int': 7694} |
| `chromeGpuPssKb` | {'int': 7694} |
| `chromeOtherPssKb` | {'int': 7694} |
| `chromeProcesses` | {'int': 7694} |
| `chromeProfiles` | {'int': 7694} |
| `chromeRendererMaxPssKb` | {'int': 7694} |
| `chromeRendererPssKb` | {'int': 7694} |
| `chromeRenderers` | {'int': 7694} |
| `chromeTabs` | {'int': 7694} |
| `chromeTabsProbedProfiles` | {'int': 7694} |
| `chromeUtilityPssKb` | {'int': 7694} |
| `desktopPssKb` | {'int': 7694} |
| `hostPssKb` | {'int': 7694} |
| `kind` | {'str': 7694} |
| `memAvailableKb` | {'int': 7694} |
| `memTotalKb` | {'int': 7694} |
| `otherPssKb` | {'int': 7694} |
| `processes` | {'int': 7694} |
| `pssFallbackProcesses` | {'int': 7694} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
