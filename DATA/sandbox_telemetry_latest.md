# sandbox_telemetry_parse — 2026-12-02 02:33:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2574585 lines=5699
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5689 |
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
| `chromeBrowserPssKb` | {'int': 5689} |
| `chromeGpuPssKb` | {'int': 5689} |
| `chromeOtherPssKb` | {'int': 5689} |
| `chromeProcesses` | {'int': 5689} |
| `chromeProfiles` | {'int': 5689} |
| `chromeRendererMaxPssKb` | {'int': 5689} |
| `chromeRendererPssKb` | {'int': 5689} |
| `chromeRenderers` | {'int': 5689} |
| `chromeTabs` | {'int': 5689} |
| `chromeTabsProbedProfiles` | {'int': 5689} |
| `chromeUtilityPssKb` | {'int': 5689} |
| `desktopPssKb` | {'int': 5689} |
| `hostPssKb` | {'int': 5689} |
| `kind` | {'str': 5689} |
| `memAvailableKb` | {'int': 5689} |
| `memTotalKb` | {'int': 5689} |
| `otherPssKb` | {'int': 5689} |
| `processes` | {'int': 5689} |
| `pssFallbackProcesses` | {'int': 5689} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
