# sandbox_telemetry_parse — 2026-12-02 07:44:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2676326 lines=5924
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5914 |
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
| `chromeBrowserPssKb` | {'int': 5914} |
| `chromeGpuPssKb` | {'int': 5914} |
| `chromeOtherPssKb` | {'int': 5914} |
| `chromeProcesses` | {'int': 5914} |
| `chromeProfiles` | {'int': 5914} |
| `chromeRendererMaxPssKb` | {'int': 5914} |
| `chromeRendererPssKb` | {'int': 5914} |
| `chromeRenderers` | {'int': 5914} |
| `chromeTabs` | {'int': 5914} |
| `chromeTabsProbedProfiles` | {'int': 5914} |
| `chromeUtilityPssKb` | {'int': 5914} |
| `desktopPssKb` | {'int': 5914} |
| `hostPssKb` | {'int': 5914} |
| `kind` | {'str': 5914} |
| `memAvailableKb` | {'int': 5914} |
| `memTotalKb` | {'int': 5914} |
| `otherPssKb` | {'int': 5914} |
| `processes` | {'int': 5914} |
| `pssFallbackProcesses` | {'int': 5914} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
