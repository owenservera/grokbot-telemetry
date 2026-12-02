# sandbox_telemetry_parse — 2026-12-02 23:57:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=177663 lines=401
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 391 |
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
| `chromeBrowserPssKb` | {'int': 391} |
| `chromeGpuPssKb` | {'int': 391} |
| `chromeOtherPssKb` | {'int': 391} |
| `chromeProcesses` | {'int': 391} |
| `chromeProfiles` | {'int': 391} |
| `chromeRendererMaxPssKb` | {'int': 391} |
| `chromeRendererPssKb` | {'int': 391} |
| `chromeRenderers` | {'int': 391} |
| `chromeTabs` | {'int': 391} |
| `chromeTabsProbedProfiles` | {'int': 391} |
| `chromeUtilityPssKb` | {'int': 391} |
| `desktopPssKb` | {'int': 391} |
| `hostPssKb` | {'int': 391} |
| `kind` | {'str': 391} |
| `memAvailableKb` | {'int': 391} |
| `memTotalKb` | {'int': 391} |
| `otherPssKb` | {'int': 391} |
| `processes` | {'int': 391} |
| `pssFallbackProcesses` | {'int': 391} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
