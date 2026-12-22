# sandbox_telemetry_parse — 2026-12-22 10:21:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7469110 lines=16202
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7288 |
| `process_role_sample` | 7288 |
| `store_fuse_start` | 1614 |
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
| `chromeBrowserPssKb` | {'int': 7288} |
| `chromeGpuPssKb` | {'int': 7288} |
| `chromeOtherPssKb` | {'int': 7288} |
| `chromeProcesses` | {'int': 7288} |
| `chromeProfiles` | {'int': 7288} |
| `chromeRendererMaxPssKb` | {'int': 7288} |
| `chromeRendererPssKb` | {'int': 7288} |
| `chromeRenderers` | {'int': 7288} |
| `chromeTabs` | {'int': 7288} |
| `chromeTabsProbedProfiles` | {'int': 7288} |
| `chromeUtilityPssKb` | {'int': 7288} |
| `desktopPssKb` | {'int': 7288} |
| `hostPssKb` | {'int': 7288} |
| `kind` | {'str': 7288} |
| `memAvailableKb` | {'int': 7288} |
| `memTotalKb` | {'int': 7288} |
| `otherPssKb` | {'int': 7288} |
| `processes` | {'int': 7288} |
| `pssFallbackProcesses` | {'int': 7288} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7288} |
| `boundedLogPssKb` | {'int': 7288} |
| `boxNodeOtherPssKb` | {'int': 7288} |
| `cookiePersistPssKb` | {'int': 7288} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7288} |
| `execDaemonWindowProcesses` | {'int': 7288} |
| `execDaemonWindowPssKb` | {'int': 7288} |
| `kind` | {'str': 7288} |
| `playwrightServerPssKb` | {'int': 7288} |
| `playwrightWorkerPssKb` | {'int': 7288} |
| `sandHostPssKb` | {'int': 7288} |
| `sessionSyncPssKb` | {'int': 7288} |
| `supervisorPssKb` | {'int': 7288} |
| `uaGovernorPssKb` | {'int': 7288} |
| `unrecognizedNodeProcesses` | {'int': 7288} |
| `unrecognizedNodePssKb` | {'int': 7288} |
| `webBotAuthPssKb` | {'int': 7288} |
| `windowRouterPssKb` | {'int': 7288} |
| `xfcePanelPssKb` | {'int': 7288} |
| `xvfbPssKb` | {'int': 7288} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1614} |
| `kind` | {'str': 1614} |
| `source` | {'str': 1614} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7288 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
