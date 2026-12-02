# sandbox_telemetry_parse — 2026-12-02 06:28:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2652365 lines=5871
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5861 |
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
| `chromeBrowserPssKb` | {'int': 5861} |
| `chromeGpuPssKb` | {'int': 5861} |
| `chromeOtherPssKb` | {'int': 5861} |
| `chromeProcesses` | {'int': 5861} |
| `chromeProfiles` | {'int': 5861} |
| `chromeRendererMaxPssKb` | {'int': 5861} |
| `chromeRendererPssKb` | {'int': 5861} |
| `chromeRenderers` | {'int': 5861} |
| `chromeTabs` | {'int': 5861} |
| `chromeTabsProbedProfiles` | {'int': 5861} |
| `chromeUtilityPssKb` | {'int': 5861} |
| `desktopPssKb` | {'int': 5861} |
| `hostPssKb` | {'int': 5861} |
| `kind` | {'str': 5861} |
| `memAvailableKb` | {'int': 5861} |
| `memTotalKb` | {'int': 5861} |
| `otherPssKb` | {'int': 5861} |
| `processes` | {'int': 5861} |
| `pssFallbackProcesses` | {'int': 5861} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
