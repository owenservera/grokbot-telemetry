# sandbox_telemetry_parse — 2026-12-02 07:35:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2672710 lines=5916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5906 |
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
| `chromeBrowserPssKb` | {'int': 5906} |
| `chromeGpuPssKb` | {'int': 5906} |
| `chromeOtherPssKb` | {'int': 5906} |
| `chromeProcesses` | {'int': 5906} |
| `chromeProfiles` | {'int': 5906} |
| `chromeRendererMaxPssKb` | {'int': 5906} |
| `chromeRendererPssKb` | {'int': 5906} |
| `chromeRenderers` | {'int': 5906} |
| `chromeTabs` | {'int': 5906} |
| `chromeTabsProbedProfiles` | {'int': 5906} |
| `chromeUtilityPssKb` | {'int': 5906} |
| `desktopPssKb` | {'int': 5906} |
| `hostPssKb` | {'int': 5906} |
| `kind` | {'str': 5906} |
| `memAvailableKb` | {'int': 5906} |
| `memTotalKb` | {'int': 5906} |
| `otherPssKb` | {'int': 5906} |
| `processes` | {'int': 5906} |
| `pssFallbackProcesses` | {'int': 5906} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
