# sandbox_telemetry_parse — 2026-12-14 17:03:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1760047 lines=3882
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1719 |
| `process_role_sample` | 1719 |
| `store_fuse_start` | 436 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1719} |
| `chromeGpuPssKb` | {'int': 1719} |
| `chromeOtherPssKb` | {'int': 1719} |
| `chromeProcesses` | {'int': 1719} |
| `chromeProfiles` | {'int': 1719} |
| `chromeRendererMaxPssKb` | {'int': 1719} |
| `chromeRendererPssKb` | {'int': 1719} |
| `chromeRenderers` | {'int': 1719} |
| `chromeTabs` | {'int': 1719} |
| `chromeTabsProbedProfiles` | {'int': 1719} |
| `chromeUtilityPssKb` | {'int': 1719} |
| `desktopPssKb` | {'int': 1719} |
| `hostPssKb` | {'int': 1719} |
| `kind` | {'str': 1719} |
| `memAvailableKb` | {'int': 1719} |
| `memTotalKb` | {'int': 1719} |
| `otherPssKb` | {'int': 1719} |
| `processes` | {'int': 1719} |
| `pssFallbackProcesses` | {'int': 1719} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1719} |
| `boundedLogPssKb` | {'int': 1719} |
| `boxNodeOtherPssKb` | {'int': 1719} |
| `cookiePersistPssKb` | {'int': 1719} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1719} |
| `execDaemonWindowProcesses` | {'int': 1719} |
| `execDaemonWindowPssKb` | {'int': 1719} |
| `kind` | {'str': 1719} |
| `playwrightServerPssKb` | {'int': 1719} |
| `playwrightWorkerPssKb` | {'int': 1719} |
| `sandHostPssKb` | {'int': 1719} |
| `sessionSyncPssKb` | {'int': 1719} |
| `supervisorPssKb` | {'int': 1719} |
| `uaGovernorPssKb` | {'int': 1719} |
| `unrecognizedNodeProcesses` | {'int': 1719} |
| `unrecognizedNodePssKb` | {'int': 1719} |
| `webBotAuthPssKb` | {'int': 1719} |
| `windowRouterPssKb` | {'int': 1719} |
| `xfcePanelPssKb` | {'int': 1719} |
| `xvfbPssKb` | {'int': 1719} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 436} |
| `kind` | {'str': 436} |
| `source` | {'str': 436} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1719 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
