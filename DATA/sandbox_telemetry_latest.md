# sandbox_telemetry_parse — 2026-12-18 21:26:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6157937 lines=13364
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6006 |
| `process_role_sample` | 6006 |
| `store_fuse_start` | 1342 |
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
| `chromeBrowserPssKb` | {'int': 6006} |
| `chromeGpuPssKb` | {'int': 6006} |
| `chromeOtherPssKb` | {'int': 6006} |
| `chromeProcesses` | {'int': 6006} |
| `chromeProfiles` | {'int': 6006} |
| `chromeRendererMaxPssKb` | {'int': 6006} |
| `chromeRendererPssKb` | {'int': 6006} |
| `chromeRenderers` | {'int': 6006} |
| `chromeTabs` | {'int': 6006} |
| `chromeTabsProbedProfiles` | {'int': 6006} |
| `chromeUtilityPssKb` | {'int': 6006} |
| `desktopPssKb` | {'int': 6006} |
| `hostPssKb` | {'int': 6006} |
| `kind` | {'str': 6006} |
| `memAvailableKb` | {'int': 6006} |
| `memTotalKb` | {'int': 6006} |
| `otherPssKb` | {'int': 6006} |
| `processes` | {'int': 6006} |
| `pssFallbackProcesses` | {'int': 6006} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6006} |
| `boundedLogPssKb` | {'int': 6006} |
| `boxNodeOtherPssKb` | {'int': 6006} |
| `cookiePersistPssKb` | {'int': 6006} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6006} |
| `execDaemonWindowProcesses` | {'int': 6006} |
| `execDaemonWindowPssKb` | {'int': 6006} |
| `kind` | {'str': 6006} |
| `playwrightServerPssKb` | {'int': 6006} |
| `playwrightWorkerPssKb` | {'int': 6006} |
| `sandHostPssKb` | {'int': 6006} |
| `sessionSyncPssKb` | {'int': 6006} |
| `supervisorPssKb` | {'int': 6006} |
| `uaGovernorPssKb` | {'int': 6006} |
| `unrecognizedNodeProcesses` | {'int': 6006} |
| `unrecognizedNodePssKb` | {'int': 6006} |
| `webBotAuthPssKb` | {'int': 6006} |
| `windowRouterPssKb` | {'int': 6006} |
| `xfcePanelPssKb` | {'int': 6006} |
| `xvfbPssKb` | {'int': 6006} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1342} |
| `kind` | {'str': 1342} |
| `source` | {'str': 1342} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6006 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
