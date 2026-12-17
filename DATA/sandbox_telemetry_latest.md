# sandbox_telemetry_parse — 2026-12-17 16:46:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4935475 lines=10716
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4812 |
| `process_role_sample` | 4812 |
| `store_fuse_start` | 1082 |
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
| `chromeBrowserPssKb` | {'int': 4812} |
| `chromeGpuPssKb` | {'int': 4812} |
| `chromeOtherPssKb` | {'int': 4812} |
| `chromeProcesses` | {'int': 4812} |
| `chromeProfiles` | {'int': 4812} |
| `chromeRendererMaxPssKb` | {'int': 4812} |
| `chromeRendererPssKb` | {'int': 4812} |
| `chromeRenderers` | {'int': 4812} |
| `chromeTabs` | {'int': 4812} |
| `chromeTabsProbedProfiles` | {'int': 4812} |
| `chromeUtilityPssKb` | {'int': 4812} |
| `desktopPssKb` | {'int': 4812} |
| `hostPssKb` | {'int': 4812} |
| `kind` | {'str': 4812} |
| `memAvailableKb` | {'int': 4812} |
| `memTotalKb` | {'int': 4812} |
| `otherPssKb` | {'int': 4812} |
| `processes` | {'int': 4812} |
| `pssFallbackProcesses` | {'int': 4812} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4812} |
| `boundedLogPssKb` | {'int': 4812} |
| `boxNodeOtherPssKb` | {'int': 4812} |
| `cookiePersistPssKb` | {'int': 4812} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4812} |
| `execDaemonWindowProcesses` | {'int': 4812} |
| `execDaemonWindowPssKb` | {'int': 4812} |
| `kind` | {'str': 4812} |
| `playwrightServerPssKb` | {'int': 4812} |
| `playwrightWorkerPssKb` | {'int': 4812} |
| `sandHostPssKb` | {'int': 4812} |
| `sessionSyncPssKb` | {'int': 4812} |
| `supervisorPssKb` | {'int': 4812} |
| `uaGovernorPssKb` | {'int': 4812} |
| `unrecognizedNodeProcesses` | {'int': 4812} |
| `unrecognizedNodePssKb` | {'int': 4812} |
| `webBotAuthPssKb` | {'int': 4812} |
| `windowRouterPssKb` | {'int': 4812} |
| `xfcePanelPssKb` | {'int': 4812} |
| `xvfbPssKb` | {'int': 4812} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1082} |
| `kind` | {'str': 1082} |
| `source` | {'str': 1082} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4812 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
