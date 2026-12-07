# sandbox_telemetry_parse — 2026-12-07 02:48:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2048945 lines=4540
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4528 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4528} |
| `chromeGpuPssKb` | {'int': 4528} |
| `chromeOtherPssKb` | {'int': 4528} |
| `chromeProcesses` | {'int': 4528} |
| `chromeProfiles` | {'int': 4528} |
| `chromeRendererMaxPssKb` | {'int': 4528} |
| `chromeRendererPssKb` | {'int': 4528} |
| `chromeRenderers` | {'int': 4528} |
| `chromeTabs` | {'int': 4528} |
| `chromeTabsProbedProfiles` | {'int': 4528} |
| `chromeUtilityPssKb` | {'int': 4528} |
| `desktopPssKb` | {'int': 4528} |
| `hostPssKb` | {'int': 4528} |
| `kind` | {'str': 4528} |
| `memAvailableKb` | {'int': 4528} |
| `memTotalKb` | {'int': 4528} |
| `otherPssKb` | {'int': 4528} |
| `processes` | {'int': 4528} |
| `pssFallbackProcesses` | {'int': 4528} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
