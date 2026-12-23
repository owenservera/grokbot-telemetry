# sandbox_telemetry_parse — 2026-12-23 07:46:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8366021 lines=18136
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8161 |
| `process_role_sample` | 8161 |
| `store_fuse_start` | 1802 |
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
| `chromeBrowserPssKb` | {'int': 8161} |
| `chromeGpuPssKb` | {'int': 8161} |
| `chromeOtherPssKb` | {'int': 8161} |
| `chromeProcesses` | {'int': 8161} |
| `chromeProfiles` | {'int': 8161} |
| `chromeRendererMaxPssKb` | {'int': 8161} |
| `chromeRendererPssKb` | {'int': 8161} |
| `chromeRenderers` | {'int': 8161} |
| `chromeTabs` | {'int': 8161} |
| `chromeTabsProbedProfiles` | {'int': 8161} |
| `chromeUtilityPssKb` | {'int': 8161} |
| `desktopPssKb` | {'int': 8161} |
| `hostPssKb` | {'int': 8161} |
| `kind` | {'str': 8161} |
| `memAvailableKb` | {'int': 8161} |
| `memTotalKb` | {'int': 8161} |
| `otherPssKb` | {'int': 8161} |
| `processes` | {'int': 8161} |
| `pssFallbackProcesses` | {'int': 8161} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8161} |
| `boundedLogPssKb` | {'int': 8161} |
| `boxNodeOtherPssKb` | {'int': 8161} |
| `cookiePersistPssKb` | {'int': 8161} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8161} |
| `execDaemonWindowProcesses` | {'int': 8161} |
| `execDaemonWindowPssKb` | {'int': 8161} |
| `kind` | {'str': 8161} |
| `playwrightServerPssKb` | {'int': 8161} |
| `playwrightWorkerPssKb` | {'int': 8161} |
| `sandHostPssKb` | {'int': 8161} |
| `sessionSyncPssKb` | {'int': 8161} |
| `supervisorPssKb` | {'int': 8161} |
| `uaGovernorPssKb` | {'int': 8161} |
| `unrecognizedNodeProcesses` | {'int': 8161} |
| `unrecognizedNodePssKb` | {'int': 8161} |
| `webBotAuthPssKb` | {'int': 8161} |
| `windowRouterPssKb` | {'int': 8161} |
| `xfcePanelPssKb` | {'int': 8161} |
| `xvfbPssKb` | {'int': 8161} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1802} |
| `kind` | {'str': 1802} |
| `source` | {'str': 1802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8161 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
