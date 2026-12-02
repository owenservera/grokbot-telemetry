# sandbox_telemetry_parse — 2026-12-02 01:47:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2558765 lines=5664
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5654 |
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
| `chromeBrowserPssKb` | {'int': 5654} |
| `chromeGpuPssKb` | {'int': 5654} |
| `chromeOtherPssKb` | {'int': 5654} |
| `chromeProcesses` | {'int': 5654} |
| `chromeProfiles` | {'int': 5654} |
| `chromeRendererMaxPssKb` | {'int': 5654} |
| `chromeRendererPssKb` | {'int': 5654} |
| `chromeRenderers` | {'int': 5654} |
| `chromeTabs` | {'int': 5654} |
| `chromeTabsProbedProfiles` | {'int': 5654} |
| `chromeUtilityPssKb` | {'int': 5654} |
| `desktopPssKb` | {'int': 5654} |
| `hostPssKb` | {'int': 5654} |
| `kind` | {'str': 5654} |
| `memAvailableKb` | {'int': 5654} |
| `memTotalKb` | {'int': 5654} |
| `otherPssKb` | {'int': 5654} |
| `processes` | {'int': 5654} |
| `pssFallbackProcesses` | {'int': 5654} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
