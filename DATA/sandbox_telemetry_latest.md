# sandbox_telemetry_parse — 2026-12-02 06:31:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2652817 lines=5872
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5862 |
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
| `chromeBrowserPssKb` | {'int': 5862} |
| `chromeGpuPssKb` | {'int': 5862} |
| `chromeOtherPssKb` | {'int': 5862} |
| `chromeProcesses` | {'int': 5862} |
| `chromeProfiles` | {'int': 5862} |
| `chromeRendererMaxPssKb` | {'int': 5862} |
| `chromeRendererPssKb` | {'int': 5862} |
| `chromeRenderers` | {'int': 5862} |
| `chromeTabs` | {'int': 5862} |
| `chromeTabsProbedProfiles` | {'int': 5862} |
| `chromeUtilityPssKb` | {'int': 5862} |
| `desktopPssKb` | {'int': 5862} |
| `hostPssKb` | {'int': 5862} |
| `kind` | {'str': 5862} |
| `memAvailableKb` | {'int': 5862} |
| `memTotalKb` | {'int': 5862} |
| `otherPssKb` | {'int': 5862} |
| `processes` | {'int': 5862} |
| `pssFallbackProcesses` | {'int': 5862} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
