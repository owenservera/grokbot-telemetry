# sandbox_telemetry_parse — 2026-12-02 08:52:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2698932 lines=5974
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5964 |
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
| `chromeBrowserPssKb` | {'int': 5964} |
| `chromeGpuPssKb` | {'int': 5964} |
| `chromeOtherPssKb` | {'int': 5964} |
| `chromeProcesses` | {'int': 5964} |
| `chromeProfiles` | {'int': 5964} |
| `chromeRendererMaxPssKb` | {'int': 5964} |
| `chromeRendererPssKb` | {'int': 5964} |
| `chromeRenderers` | {'int': 5964} |
| `chromeTabs` | {'int': 5964} |
| `chromeTabsProbedProfiles` | {'int': 5964} |
| `chromeUtilityPssKb` | {'int': 5964} |
| `desktopPssKb` | {'int': 5964} |
| `hostPssKb` | {'int': 5964} |
| `kind` | {'str': 5964} |
| `memAvailableKb` | {'int': 5964} |
| `memTotalKb` | {'int': 5964} |
| `otherPssKb` | {'int': 5964} |
| `processes` | {'int': 5964} |
| `pssFallbackProcesses` | {'int': 5964} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
