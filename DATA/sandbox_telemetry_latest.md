# sandbox_telemetry_parse — 2026-12-02 02:50:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2581370 lines=5714
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5704 |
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
| `chromeBrowserPssKb` | {'int': 5704} |
| `chromeGpuPssKb` | {'int': 5704} |
| `chromeOtherPssKb` | {'int': 5704} |
| `chromeProcesses` | {'int': 5704} |
| `chromeProfiles` | {'int': 5704} |
| `chromeRendererMaxPssKb` | {'int': 5704} |
| `chromeRendererPssKb` | {'int': 5704} |
| `chromeRenderers` | {'int': 5704} |
| `chromeTabs` | {'int': 5704} |
| `chromeTabsProbedProfiles` | {'int': 5704} |
| `chromeUtilityPssKb` | {'int': 5704} |
| `desktopPssKb` | {'int': 5704} |
| `hostPssKb` | {'int': 5704} |
| `kind` | {'str': 5704} |
| `memAvailableKb` | {'int': 5704} |
| `memTotalKb` | {'int': 5704} |
| `otherPssKb` | {'int': 5704} |
| `processes` | {'int': 5704} |
| `pssFallbackProcesses` | {'int': 5704} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
