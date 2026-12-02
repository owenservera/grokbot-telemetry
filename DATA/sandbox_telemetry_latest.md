# sandbox_telemetry_parse — 2026-12-02 14:32:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2807915 lines=6215
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6205 |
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
| `chromeBrowserPssKb` | {'int': 6205} |
| `chromeGpuPssKb` | {'int': 6205} |
| `chromeOtherPssKb` | {'int': 6205} |
| `chromeProcesses` | {'int': 6205} |
| `chromeProfiles` | {'int': 6205} |
| `chromeRendererMaxPssKb` | {'int': 6205} |
| `chromeRendererPssKb` | {'int': 6205} |
| `chromeRenderers` | {'int': 6205} |
| `chromeTabs` | {'int': 6205} |
| `chromeTabsProbedProfiles` | {'int': 6205} |
| `chromeUtilityPssKb` | {'int': 6205} |
| `desktopPssKb` | {'int': 6205} |
| `hostPssKb` | {'int': 6205} |
| `kind` | {'str': 6205} |
| `memAvailableKb` | {'int': 6205} |
| `memTotalKb` | {'int': 6205} |
| `otherPssKb` | {'int': 6205} |
| `processes` | {'int': 6205} |
| `pssFallbackProcesses` | {'int': 6205} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
