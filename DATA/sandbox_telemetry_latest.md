# sandbox_telemetry_parse — 2026-12-23 04:59:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8226269 lines=17846
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8024 |
| `process_role_sample` | 8024 |
| `store_fuse_start` | 1786 |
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
| `chromeBrowserPssKb` | {'int': 8024} |
| `chromeGpuPssKb` | {'int': 8024} |
| `chromeOtherPssKb` | {'int': 8024} |
| `chromeProcesses` | {'int': 8024} |
| `chromeProfiles` | {'int': 8024} |
| `chromeRendererMaxPssKb` | {'int': 8024} |
| `chromeRendererPssKb` | {'int': 8024} |
| `chromeRenderers` | {'int': 8024} |
| `chromeTabs` | {'int': 8024} |
| `chromeTabsProbedProfiles` | {'int': 8024} |
| `chromeUtilityPssKb` | {'int': 8024} |
| `desktopPssKb` | {'int': 8024} |
| `hostPssKb` | {'int': 8024} |
| `kind` | {'str': 8024} |
| `memAvailableKb` | {'int': 8024} |
| `memTotalKb` | {'int': 8024} |
| `otherPssKb` | {'int': 8024} |
| `processes` | {'int': 8024} |
| `pssFallbackProcesses` | {'int': 8024} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8024} |
| `boundedLogPssKb` | {'int': 8024} |
| `boxNodeOtherPssKb` | {'int': 8024} |
| `cookiePersistPssKb` | {'int': 8024} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8024} |
| `execDaemonWindowProcesses` | {'int': 8024} |
| `execDaemonWindowPssKb` | {'int': 8024} |
| `kind` | {'str': 8024} |
| `playwrightServerPssKb` | {'int': 8024} |
| `playwrightWorkerPssKb` | {'int': 8024} |
| `sandHostPssKb` | {'int': 8024} |
| `sessionSyncPssKb` | {'int': 8024} |
| `supervisorPssKb` | {'int': 8024} |
| `uaGovernorPssKb` | {'int': 8024} |
| `unrecognizedNodeProcesses` | {'int': 8024} |
| `unrecognizedNodePssKb` | {'int': 8024} |
| `webBotAuthPssKb` | {'int': 8024} |
| `windowRouterPssKb` | {'int': 8024} |
| `xfcePanelPssKb` | {'int': 8024} |
| `xvfbPssKb` | {'int': 8024} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1786} |
| `kind` | {'str': 1786} |
| `source` | {'str': 1786} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8024 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
