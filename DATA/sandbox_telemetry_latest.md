# sandbox_telemetry_parse — 2026-12-02 04:46:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2620698 lines=5801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5791 |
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
| `chromeBrowserPssKb` | {'int': 5791} |
| `chromeGpuPssKb` | {'int': 5791} |
| `chromeOtherPssKb` | {'int': 5791} |
| `chromeProcesses` | {'int': 5791} |
| `chromeProfiles` | {'int': 5791} |
| `chromeRendererMaxPssKb` | {'int': 5791} |
| `chromeRendererPssKb` | {'int': 5791} |
| `chromeRenderers` | {'int': 5791} |
| `chromeTabs` | {'int': 5791} |
| `chromeTabsProbedProfiles` | {'int': 5791} |
| `chromeUtilityPssKb` | {'int': 5791} |
| `desktopPssKb` | {'int': 5791} |
| `hostPssKb` | {'int': 5791} |
| `kind` | {'str': 5791} |
| `memAvailableKb` | {'int': 5791} |
| `memTotalKb` | {'int': 5791} |
| `otherPssKb` | {'int': 5791} |
| `processes` | {'int': 5791} |
| `pssFallbackProcesses` | {'int': 5791} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
