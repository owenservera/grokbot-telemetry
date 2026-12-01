# sandbox_telemetry_parse — 2026-12-01 19:22:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2439384 lines=5400
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5390 |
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
| `chromeBrowserPssKb` | {'int': 5390} |
| `chromeGpuPssKb` | {'int': 5390} |
| `chromeOtherPssKb` | {'int': 5390} |
| `chromeProcesses` | {'int': 5390} |
| `chromeProfiles` | {'int': 5390} |
| `chromeRendererMaxPssKb` | {'int': 5390} |
| `chromeRendererPssKb` | {'int': 5390} |
| `chromeRenderers` | {'int': 5390} |
| `chromeTabs` | {'int': 5390} |
| `chromeTabsProbedProfiles` | {'int': 5390} |
| `chromeUtilityPssKb` | {'int': 5390} |
| `desktopPssKb` | {'int': 5390} |
| `hostPssKb` | {'int': 5390} |
| `kind` | {'str': 5390} |
| `memAvailableKb` | {'int': 5390} |
| `memTotalKb` | {'int': 5390} |
| `otherPssKb` | {'int': 5390} |
| `processes` | {'int': 5390} |
| `pssFallbackProcesses` | {'int': 5390} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
