# sandbox_telemetry_parse — 2026-12-18 02:07:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5343786 lines=11594
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5210 |
| `process_role_sample` | 5210 |
| `store_fuse_start` | 1164 |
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
| `chromeBrowserPssKb` | {'int': 5210} |
| `chromeGpuPssKb` | {'int': 5210} |
| `chromeOtherPssKb` | {'int': 5210} |
| `chromeProcesses` | {'int': 5210} |
| `chromeProfiles` | {'int': 5210} |
| `chromeRendererMaxPssKb` | {'int': 5210} |
| `chromeRendererPssKb` | {'int': 5210} |
| `chromeRenderers` | {'int': 5210} |
| `chromeTabs` | {'int': 5210} |
| `chromeTabsProbedProfiles` | {'int': 5210} |
| `chromeUtilityPssKb` | {'int': 5210} |
| `desktopPssKb` | {'int': 5210} |
| `hostPssKb` | {'int': 5210} |
| `kind` | {'str': 5210} |
| `memAvailableKb` | {'int': 5210} |
| `memTotalKb` | {'int': 5210} |
| `otherPssKb` | {'int': 5210} |
| `processes` | {'int': 5210} |
| `pssFallbackProcesses` | {'int': 5210} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5210} |
| `boundedLogPssKb` | {'int': 5210} |
| `boxNodeOtherPssKb` | {'int': 5210} |
| `cookiePersistPssKb` | {'int': 5210} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5210} |
| `execDaemonWindowProcesses` | {'int': 5210} |
| `execDaemonWindowPssKb` | {'int': 5210} |
| `kind` | {'str': 5210} |
| `playwrightServerPssKb` | {'int': 5210} |
| `playwrightWorkerPssKb` | {'int': 5210} |
| `sandHostPssKb` | {'int': 5210} |
| `sessionSyncPssKb` | {'int': 5210} |
| `supervisorPssKb` | {'int': 5210} |
| `uaGovernorPssKb` | {'int': 5210} |
| `unrecognizedNodeProcesses` | {'int': 5210} |
| `unrecognizedNodePssKb` | {'int': 5210} |
| `webBotAuthPssKb` | {'int': 5210} |
| `windowRouterPssKb` | {'int': 5210} |
| `xfcePanelPssKb` | {'int': 5210} |
| `xvfbPssKb` | {'int': 5210} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1164} |
| `kind` | {'str': 1164} |
| `source` | {'str': 1164} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5210 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
