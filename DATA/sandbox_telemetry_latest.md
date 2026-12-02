# sandbox_telemetry_parse — 2026-12-02 21:11:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=120209 lines=274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 264 |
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
| `chromeBrowserPssKb` | {'int': 264} |
| `chromeGpuPssKb` | {'int': 264} |
| `chromeOtherPssKb` | {'int': 264} |
| `chromeProcesses` | {'int': 264} |
| `chromeProfiles` | {'int': 264} |
| `chromeRendererMaxPssKb` | {'int': 264} |
| `chromeRendererPssKb` | {'int': 264} |
| `chromeRenderers` | {'int': 264} |
| `chromeTabs` | {'int': 264} |
| `chromeTabsProbedProfiles` | {'int': 264} |
| `chromeUtilityPssKb` | {'int': 264} |
| `desktopPssKb` | {'int': 264} |
| `hostPssKb` | {'int': 264} |
| `kind` | {'str': 264} |
| `memAvailableKb` | {'int': 264} |
| `memTotalKb` | {'int': 264} |
| `otherPssKb` | {'int': 264} |
| `processes` | {'int': 264} |
| `pssFallbackProcesses` | {'int': 264} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
