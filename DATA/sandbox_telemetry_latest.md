# sandbox_telemetry_parse — 2026-12-02 10:26:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2732852 lines=6049
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6039 |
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
| `chromeBrowserPssKb` | {'int': 6039} |
| `chromeGpuPssKb` | {'int': 6039} |
| `chromeOtherPssKb` | {'int': 6039} |
| `chromeProcesses` | {'int': 6039} |
| `chromeProfiles` | {'int': 6039} |
| `chromeRendererMaxPssKb` | {'int': 6039} |
| `chromeRendererPssKb` | {'int': 6039} |
| `chromeRenderers` | {'int': 6039} |
| `chromeTabs` | {'int': 6039} |
| `chromeTabsProbedProfiles` | {'int': 6039} |
| `chromeUtilityPssKb` | {'int': 6039} |
| `desktopPssKb` | {'int': 6039} |
| `hostPssKb` | {'int': 6039} |
| `kind` | {'str': 6039} |
| `memAvailableKb` | {'int': 6039} |
| `memTotalKb` | {'int': 6039} |
| `otherPssKb` | {'int': 6039} |
| `processes` | {'int': 6039} |
| `pssFallbackProcesses` | {'int': 6039} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
