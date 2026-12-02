# sandbox_telemetry_parse — 2026-12-02 19:01:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=78153 lines=181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 171 |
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
| `chromeBrowserPssKb` | {'int': 171} |
| `chromeGpuPssKb` | {'int': 171} |
| `chromeOtherPssKb` | {'int': 171} |
| `chromeProcesses` | {'int': 171} |
| `chromeProfiles` | {'int': 171} |
| `chromeRendererMaxPssKb` | {'int': 171} |
| `chromeRendererPssKb` | {'int': 171} |
| `chromeRenderers` | {'int': 171} |
| `chromeTabs` | {'int': 171} |
| `chromeTabsProbedProfiles` | {'int': 171} |
| `chromeUtilityPssKb` | {'int': 171} |
| `desktopPssKb` | {'int': 171} |
| `hostPssKb` | {'int': 171} |
| `kind` | {'str': 171} |
| `memAvailableKb` | {'int': 171} |
| `memTotalKb` | {'int': 171} |
| `otherPssKb` | {'int': 171} |
| `processes` | {'int': 171} |
| `pssFallbackProcesses` | {'int': 171} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
