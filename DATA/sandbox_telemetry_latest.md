# sandbox_telemetry_parse — 2026-12-18 21:03:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6136588 lines=13319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5985 |
| `process_role_sample` | 5985 |
| `store_fuse_start` | 1339 |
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
| `chromeBrowserPssKb` | {'int': 5985} |
| `chromeGpuPssKb` | {'int': 5985} |
| `chromeOtherPssKb` | {'int': 5985} |
| `chromeProcesses` | {'int': 5985} |
| `chromeProfiles` | {'int': 5985} |
| `chromeRendererMaxPssKb` | {'int': 5985} |
| `chromeRendererPssKb` | {'int': 5985} |
| `chromeRenderers` | {'int': 5985} |
| `chromeTabs` | {'int': 5985} |
| `chromeTabsProbedProfiles` | {'int': 5985} |
| `chromeUtilityPssKb` | {'int': 5985} |
| `desktopPssKb` | {'int': 5985} |
| `hostPssKb` | {'int': 5985} |
| `kind` | {'str': 5985} |
| `memAvailableKb` | {'int': 5985} |
| `memTotalKb` | {'int': 5985} |
| `otherPssKb` | {'int': 5985} |
| `processes` | {'int': 5985} |
| `pssFallbackProcesses` | {'int': 5985} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5985} |
| `boundedLogPssKb` | {'int': 5985} |
| `boxNodeOtherPssKb` | {'int': 5985} |
| `cookiePersistPssKb` | {'int': 5985} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5985} |
| `execDaemonWindowProcesses` | {'int': 5985} |
| `execDaemonWindowPssKb` | {'int': 5985} |
| `kind` | {'str': 5985} |
| `playwrightServerPssKb` | {'int': 5985} |
| `playwrightWorkerPssKb` | {'int': 5985} |
| `sandHostPssKb` | {'int': 5985} |
| `sessionSyncPssKb` | {'int': 5985} |
| `supervisorPssKb` | {'int': 5985} |
| `uaGovernorPssKb` | {'int': 5985} |
| `unrecognizedNodeProcesses` | {'int': 5985} |
| `unrecognizedNodePssKb` | {'int': 5985} |
| `webBotAuthPssKb` | {'int': 5985} |
| `windowRouterPssKb` | {'int': 5985} |
| `xfcePanelPssKb` | {'int': 5985} |
| `xvfbPssKb` | {'int': 5985} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1339} |
| `kind` | {'str': 1339} |
| `source` | {'str': 1339} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5985 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
