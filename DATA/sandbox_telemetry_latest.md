# sandbox_telemetry_parse — 2026-12-22 17:34:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7764187 lines=16841
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7575 |
| `process_role_sample` | 7575 |
| `store_fuse_start` | 1679 |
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
| `chromeBrowserPssKb` | {'int': 7575} |
| `chromeGpuPssKb` | {'int': 7575} |
| `chromeOtherPssKb` | {'int': 7575} |
| `chromeProcesses` | {'int': 7575} |
| `chromeProfiles` | {'int': 7575} |
| `chromeRendererMaxPssKb` | {'int': 7575} |
| `chromeRendererPssKb` | {'int': 7575} |
| `chromeRenderers` | {'int': 7575} |
| `chromeTabs` | {'int': 7575} |
| `chromeTabsProbedProfiles` | {'int': 7575} |
| `chromeUtilityPssKb` | {'int': 7575} |
| `desktopPssKb` | {'int': 7575} |
| `hostPssKb` | {'int': 7575} |
| `kind` | {'str': 7575} |
| `memAvailableKb` | {'int': 7575} |
| `memTotalKb` | {'int': 7575} |
| `otherPssKb` | {'int': 7575} |
| `processes` | {'int': 7575} |
| `pssFallbackProcesses` | {'int': 7575} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7575} |
| `boundedLogPssKb` | {'int': 7575} |
| `boxNodeOtherPssKb` | {'int': 7575} |
| `cookiePersistPssKb` | {'int': 7575} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7575} |
| `execDaemonWindowProcesses` | {'int': 7575} |
| `execDaemonWindowPssKb` | {'int': 7575} |
| `kind` | {'str': 7575} |
| `playwrightServerPssKb` | {'int': 7575} |
| `playwrightWorkerPssKb` | {'int': 7575} |
| `sandHostPssKb` | {'int': 7575} |
| `sessionSyncPssKb` | {'int': 7575} |
| `supervisorPssKb` | {'int': 7575} |
| `uaGovernorPssKb` | {'int': 7575} |
| `unrecognizedNodeProcesses` | {'int': 7575} |
| `unrecognizedNodePssKb` | {'int': 7575} |
| `webBotAuthPssKb` | {'int': 7575} |
| `windowRouterPssKb` | {'int': 7575} |
| `xfcePanelPssKb` | {'int': 7575} |
| `xvfbPssKb` | {'int': 7575} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1679} |
| `kind` | {'str': 1679} |
| `source` | {'str': 1679} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7575 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
