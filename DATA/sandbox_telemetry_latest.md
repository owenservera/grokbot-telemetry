# sandbox_telemetry_parse — 2026-12-16 00:57:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3134010 lines=6861
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3056 |
| `process_role_sample` | 3056 |
| `store_fuse_start` | 739 |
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
| `chromeBrowserPssKb` | {'int': 3056} |
| `chromeGpuPssKb` | {'int': 3056} |
| `chromeOtherPssKb` | {'int': 3056} |
| `chromeProcesses` | {'int': 3056} |
| `chromeProfiles` | {'int': 3056} |
| `chromeRendererMaxPssKb` | {'int': 3056} |
| `chromeRendererPssKb` | {'int': 3056} |
| `chromeRenderers` | {'int': 3056} |
| `chromeTabs` | {'int': 3056} |
| `chromeTabsProbedProfiles` | {'int': 3056} |
| `chromeUtilityPssKb` | {'int': 3056} |
| `desktopPssKb` | {'int': 3056} |
| `hostPssKb` | {'int': 3056} |
| `kind` | {'str': 3056} |
| `memAvailableKb` | {'int': 3056} |
| `memTotalKb` | {'int': 3056} |
| `otherPssKb` | {'int': 3056} |
| `processes` | {'int': 3056} |
| `pssFallbackProcesses` | {'int': 3056} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3056} |
| `boundedLogPssKb` | {'int': 3056} |
| `boxNodeOtherPssKb` | {'int': 3056} |
| `cookiePersistPssKb` | {'int': 3056} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3056} |
| `execDaemonWindowProcesses` | {'int': 3056} |
| `execDaemonWindowPssKb` | {'int': 3056} |
| `kind` | {'str': 3056} |
| `playwrightServerPssKb` | {'int': 3056} |
| `playwrightWorkerPssKb` | {'int': 3056} |
| `sandHostPssKb` | {'int': 3056} |
| `sessionSyncPssKb` | {'int': 3056} |
| `supervisorPssKb` | {'int': 3056} |
| `uaGovernorPssKb` | {'int': 3056} |
| `unrecognizedNodeProcesses` | {'int': 3056} |
| `unrecognizedNodePssKb` | {'int': 3056} |
| `webBotAuthPssKb` | {'int': 3056} |
| `windowRouterPssKb` | {'int': 3056} |
| `xfcePanelPssKb` | {'int': 3056} |
| `xvfbPssKb` | {'int': 3056} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 739} |
| `kind` | {'str': 739} |
| `source` | {'str': 739} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3056 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
