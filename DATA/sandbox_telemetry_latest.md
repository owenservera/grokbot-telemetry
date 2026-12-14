# sandbox_telemetry_parse — 2026-12-14 19:26:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1855957 lines=4094
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1812 |
| `process_role_sample` | 1812 |
| `store_fuse_start` | 462 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1812} |
| `chromeGpuPssKb` | {'int': 1812} |
| `chromeOtherPssKb` | {'int': 1812} |
| `chromeProcesses` | {'int': 1812} |
| `chromeProfiles` | {'int': 1812} |
| `chromeRendererMaxPssKb` | {'int': 1812} |
| `chromeRendererPssKb` | {'int': 1812} |
| `chromeRenderers` | {'int': 1812} |
| `chromeTabs` | {'int': 1812} |
| `chromeTabsProbedProfiles` | {'int': 1812} |
| `chromeUtilityPssKb` | {'int': 1812} |
| `desktopPssKb` | {'int': 1812} |
| `hostPssKb` | {'int': 1812} |
| `kind` | {'str': 1812} |
| `memAvailableKb` | {'int': 1812} |
| `memTotalKb` | {'int': 1812} |
| `otherPssKb` | {'int': 1812} |
| `processes` | {'int': 1812} |
| `pssFallbackProcesses` | {'int': 1812} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1812} |
| `boundedLogPssKb` | {'int': 1812} |
| `boxNodeOtherPssKb` | {'int': 1812} |
| `cookiePersistPssKb` | {'int': 1812} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1812} |
| `execDaemonWindowProcesses` | {'int': 1812} |
| `execDaemonWindowPssKb` | {'int': 1812} |
| `kind` | {'str': 1812} |
| `playwrightServerPssKb` | {'int': 1812} |
| `playwrightWorkerPssKb` | {'int': 1812} |
| `sandHostPssKb` | {'int': 1812} |
| `sessionSyncPssKb` | {'int': 1812} |
| `supervisorPssKb` | {'int': 1812} |
| `uaGovernorPssKb` | {'int': 1812} |
| `unrecognizedNodeProcesses` | {'int': 1812} |
| `unrecognizedNodePssKb` | {'int': 1812} |
| `webBotAuthPssKb` | {'int': 1812} |
| `windowRouterPssKb` | {'int': 1812} |
| `xfcePanelPssKb` | {'int': 1812} |
| `xvfbPssKb` | {'int': 1812} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 462} |
| `kind` | {'str': 462} |
| `source` | {'str': 462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1812 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
