# sandbox_telemetry_parse — 2026-12-02 03:25:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2592218 lines=5738
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5728 |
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
| `chromeBrowserPssKb` | {'int': 5728} |
| `chromeGpuPssKb` | {'int': 5728} |
| `chromeOtherPssKb` | {'int': 5728} |
| `chromeProcesses` | {'int': 5728} |
| `chromeProfiles` | {'int': 5728} |
| `chromeRendererMaxPssKb` | {'int': 5728} |
| `chromeRendererPssKb` | {'int': 5728} |
| `chromeRenderers` | {'int': 5728} |
| `chromeTabs` | {'int': 5728} |
| `chromeTabsProbedProfiles` | {'int': 5728} |
| `chromeUtilityPssKb` | {'int': 5728} |
| `desktopPssKb` | {'int': 5728} |
| `hostPssKb` | {'int': 5728} |
| `kind` | {'str': 5728} |
| `memAvailableKb` | {'int': 5728} |
| `memTotalKb` | {'int': 5728} |
| `otherPssKb` | {'int': 5728} |
| `processes` | {'int': 5728} |
| `pssFallbackProcesses` | {'int': 5728} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
