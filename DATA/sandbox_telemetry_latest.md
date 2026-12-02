# sandbox_telemetry_parse — 2026-12-02 11:21:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2748678 lines=6084
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6074 |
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
| `chromeBrowserPssKb` | {'int': 6074} |
| `chromeGpuPssKb` | {'int': 6074} |
| `chromeOtherPssKb` | {'int': 6074} |
| `chromeProcesses` | {'int': 6074} |
| `chromeProfiles` | {'int': 6074} |
| `chromeRendererMaxPssKb` | {'int': 6074} |
| `chromeRendererPssKb` | {'int': 6074} |
| `chromeRenderers` | {'int': 6074} |
| `chromeTabs` | {'int': 6074} |
| `chromeTabsProbedProfiles` | {'int': 6074} |
| `chromeUtilityPssKb` | {'int': 6074} |
| `desktopPssKb` | {'int': 6074} |
| `hostPssKb` | {'int': 6074} |
| `kind` | {'str': 6074} |
| `memAvailableKb` | {'int': 6074} |
| `memTotalKb` | {'int': 6074} |
| `otherPssKb` | {'int': 6074} |
| `processes` | {'int': 6074} |
| `pssFallbackProcesses` | {'int': 6074} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
