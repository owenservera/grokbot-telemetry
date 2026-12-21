# sandbox_telemetry_parse — 2026-12-21 21:50:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6948429 lines=15065
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6780 |
| `process_role_sample` | 6780 |
| `store_fuse_start` | 1493 |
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
| `chromeBrowserPssKb` | {'int': 6780} |
| `chromeGpuPssKb` | {'int': 6780} |
| `chromeOtherPssKb` | {'int': 6780} |
| `chromeProcesses` | {'int': 6780} |
| `chromeProfiles` | {'int': 6780} |
| `chromeRendererMaxPssKb` | {'int': 6780} |
| `chromeRendererPssKb` | {'int': 6780} |
| `chromeRenderers` | {'int': 6780} |
| `chromeTabs` | {'int': 6780} |
| `chromeTabsProbedProfiles` | {'int': 6780} |
| `chromeUtilityPssKb` | {'int': 6780} |
| `desktopPssKb` | {'int': 6780} |
| `hostPssKb` | {'int': 6780} |
| `kind` | {'str': 6780} |
| `memAvailableKb` | {'int': 6780} |
| `memTotalKb` | {'int': 6780} |
| `otherPssKb` | {'int': 6780} |
| `processes` | {'int': 6780} |
| `pssFallbackProcesses` | {'int': 6780} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6780} |
| `boundedLogPssKb` | {'int': 6780} |
| `boxNodeOtherPssKb` | {'int': 6780} |
| `cookiePersistPssKb` | {'int': 6780} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6780} |
| `execDaemonWindowProcesses` | {'int': 6780} |
| `execDaemonWindowPssKb` | {'int': 6780} |
| `kind` | {'str': 6780} |
| `playwrightServerPssKb` | {'int': 6780} |
| `playwrightWorkerPssKb` | {'int': 6780} |
| `sandHostPssKb` | {'int': 6780} |
| `sessionSyncPssKb` | {'int': 6780} |
| `supervisorPssKb` | {'int': 6780} |
| `uaGovernorPssKb` | {'int': 6780} |
| `unrecognizedNodeProcesses` | {'int': 6780} |
| `unrecognizedNodePssKb` | {'int': 6780} |
| `webBotAuthPssKb` | {'int': 6780} |
| `windowRouterPssKb` | {'int': 6780} |
| `xfcePanelPssKb` | {'int': 6780} |
| `xvfbPssKb` | {'int': 6780} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1493} |
| `kind` | {'str': 1493} |
| `source` | {'str': 1493} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6780 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
