# sandbox_telemetry_parse — 2026-12-02 07:21:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2668188 lines=5906
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5896 |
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
| `chromeBrowserPssKb` | {'int': 5896} |
| `chromeGpuPssKb` | {'int': 5896} |
| `chromeOtherPssKb` | {'int': 5896} |
| `chromeProcesses` | {'int': 5896} |
| `chromeProfiles` | {'int': 5896} |
| `chromeRendererMaxPssKb` | {'int': 5896} |
| `chromeRendererPssKb` | {'int': 5896} |
| `chromeRenderers` | {'int': 5896} |
| `chromeTabs` | {'int': 5896} |
| `chromeTabsProbedProfiles` | {'int': 5896} |
| `chromeUtilityPssKb` | {'int': 5896} |
| `desktopPssKb` | {'int': 5896} |
| `hostPssKb` | {'int': 5896} |
| `kind` | {'str': 5896} |
| `memAvailableKb` | {'int': 5896} |
| `memTotalKb` | {'int': 5896} |
| `otherPssKb` | {'int': 5896} |
| `processes` | {'int': 5896} |
| `pssFallbackProcesses` | {'int': 5896} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
