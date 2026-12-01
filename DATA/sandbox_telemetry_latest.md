# sandbox_telemetry_parse — 2026-12-01 22:07:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2488214 lines=5508
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5498 |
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
| `chromeBrowserPssKb` | {'int': 5498} |
| `chromeGpuPssKb` | {'int': 5498} |
| `chromeOtherPssKb` | {'int': 5498} |
| `chromeProcesses` | {'int': 5498} |
| `chromeProfiles` | {'int': 5498} |
| `chromeRendererMaxPssKb` | {'int': 5498} |
| `chromeRendererPssKb` | {'int': 5498} |
| `chromeRenderers` | {'int': 5498} |
| `chromeTabs` | {'int': 5498} |
| `chromeTabsProbedProfiles` | {'int': 5498} |
| `chromeUtilityPssKb` | {'int': 5498} |
| `desktopPssKb` | {'int': 5498} |
| `hostPssKb` | {'int': 5498} |
| `kind` | {'str': 5498} |
| `memAvailableKb` | {'int': 5498} |
| `memTotalKb` | {'int': 5498} |
| `otherPssKb` | {'int': 5498} |
| `processes` | {'int': 5498} |
| `pssFallbackProcesses` | {'int': 5498} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
