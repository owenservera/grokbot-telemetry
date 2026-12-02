# sandbox_telemetry_parse — 2026-12-02 06:10:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2646936 lines=5859
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5849 |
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
| `chromeBrowserPssKb` | {'int': 5849} |
| `chromeGpuPssKb` | {'int': 5849} |
| `chromeOtherPssKb` | {'int': 5849} |
| `chromeProcesses` | {'int': 5849} |
| `chromeProfiles` | {'int': 5849} |
| `chromeRendererMaxPssKb` | {'int': 5849} |
| `chromeRendererPssKb` | {'int': 5849} |
| `chromeRenderers` | {'int': 5849} |
| `chromeTabs` | {'int': 5849} |
| `chromeTabsProbedProfiles` | {'int': 5849} |
| `chromeUtilityPssKb` | {'int': 5849} |
| `desktopPssKb` | {'int': 5849} |
| `hostPssKb` | {'int': 5849} |
| `kind` | {'str': 5849} |
| `memAvailableKb` | {'int': 5849} |
| `memTotalKb` | {'int': 5849} |
| `otherPssKb` | {'int': 5849} |
| `processes` | {'int': 5849} |
| `pssFallbackProcesses` | {'int': 5849} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
