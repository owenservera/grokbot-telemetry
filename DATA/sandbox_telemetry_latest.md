# sandbox_telemetry_parse — 2026-12-02 14:52:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2816522 lines=6234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6224 |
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
| `chromeBrowserPssKb` | {'int': 6224} |
| `chromeGpuPssKb` | {'int': 6224} |
| `chromeOtherPssKb` | {'int': 6224} |
| `chromeProcesses` | {'int': 6224} |
| `chromeProfiles` | {'int': 6224} |
| `chromeRendererMaxPssKb` | {'int': 6224} |
| `chromeRendererPssKb` | {'int': 6224} |
| `chromeRenderers` | {'int': 6224} |
| `chromeTabs` | {'int': 6224} |
| `chromeTabsProbedProfiles` | {'int': 6224} |
| `chromeUtilityPssKb` | {'int': 6224} |
| `desktopPssKb` | {'int': 6224} |
| `hostPssKb` | {'int': 6224} |
| `kind` | {'str': 6224} |
| `memAvailableKb` | {'int': 6224} |
| `memTotalKb` | {'int': 6224} |
| `otherPssKb` | {'int': 6224} |
| `processes` | {'int': 6224} |
| `pssFallbackProcesses` | {'int': 6224} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
