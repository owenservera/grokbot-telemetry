# sandbox_telemetry_parse — 2026-12-23 04:01:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8183259 lines=17755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7982 |
| `process_role_sample` | 7982 |
| `store_fuse_start` | 1779 |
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
| `chromeBrowserPssKb` | {'int': 7982} |
| `chromeGpuPssKb` | {'int': 7982} |
| `chromeOtherPssKb` | {'int': 7982} |
| `chromeProcesses` | {'int': 7982} |
| `chromeProfiles` | {'int': 7982} |
| `chromeRendererMaxPssKb` | {'int': 7982} |
| `chromeRendererPssKb` | {'int': 7982} |
| `chromeRenderers` | {'int': 7982} |
| `chromeTabs` | {'int': 7982} |
| `chromeTabsProbedProfiles` | {'int': 7982} |
| `chromeUtilityPssKb` | {'int': 7982} |
| `desktopPssKb` | {'int': 7982} |
| `hostPssKb` | {'int': 7982} |
| `kind` | {'str': 7982} |
| `memAvailableKb` | {'int': 7982} |
| `memTotalKb` | {'int': 7982} |
| `otherPssKb` | {'int': 7982} |
| `processes` | {'int': 7982} |
| `pssFallbackProcesses` | {'int': 7982} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7982} |
| `boundedLogPssKb` | {'int': 7982} |
| `boxNodeOtherPssKb` | {'int': 7982} |
| `cookiePersistPssKb` | {'int': 7982} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7982} |
| `execDaemonWindowProcesses` | {'int': 7982} |
| `execDaemonWindowPssKb` | {'int': 7982} |
| `kind` | {'str': 7982} |
| `playwrightServerPssKb` | {'int': 7982} |
| `playwrightWorkerPssKb` | {'int': 7982} |
| `sandHostPssKb` | {'int': 7982} |
| `sessionSyncPssKb` | {'int': 7982} |
| `supervisorPssKb` | {'int': 7982} |
| `uaGovernorPssKb` | {'int': 7982} |
| `unrecognizedNodeProcesses` | {'int': 7982} |
| `unrecognizedNodePssKb` | {'int': 7982} |
| `webBotAuthPssKb` | {'int': 7982} |
| `windowRouterPssKb` | {'int': 7982} |
| `xfcePanelPssKb` | {'int': 7982} |
| `xvfbPssKb` | {'int': 7982} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1779} |
| `kind` | {'str': 1779} |
| `source` | {'str': 1779} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7982 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
