# sandbox_telemetry_parse — 2026-12-23 07:14:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8340353 lines=18081
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8136 |
| `process_role_sample` | 8136 |
| `store_fuse_start` | 1797 |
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
| `chromeBrowserPssKb` | {'int': 8136} |
| `chromeGpuPssKb` | {'int': 8136} |
| `chromeOtherPssKb` | {'int': 8136} |
| `chromeProcesses` | {'int': 8136} |
| `chromeProfiles` | {'int': 8136} |
| `chromeRendererMaxPssKb` | {'int': 8136} |
| `chromeRendererPssKb` | {'int': 8136} |
| `chromeRenderers` | {'int': 8136} |
| `chromeTabs` | {'int': 8136} |
| `chromeTabsProbedProfiles` | {'int': 8136} |
| `chromeUtilityPssKb` | {'int': 8136} |
| `desktopPssKb` | {'int': 8136} |
| `hostPssKb` | {'int': 8136} |
| `kind` | {'str': 8136} |
| `memAvailableKb` | {'int': 8136} |
| `memTotalKb` | {'int': 8136} |
| `otherPssKb` | {'int': 8136} |
| `processes` | {'int': 8136} |
| `pssFallbackProcesses` | {'int': 8136} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8136} |
| `boundedLogPssKb` | {'int': 8136} |
| `boxNodeOtherPssKb` | {'int': 8136} |
| `cookiePersistPssKb` | {'int': 8136} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8136} |
| `execDaemonWindowProcesses` | {'int': 8136} |
| `execDaemonWindowPssKb` | {'int': 8136} |
| `kind` | {'str': 8136} |
| `playwrightServerPssKb` | {'int': 8136} |
| `playwrightWorkerPssKb` | {'int': 8136} |
| `sandHostPssKb` | {'int': 8136} |
| `sessionSyncPssKb` | {'int': 8136} |
| `supervisorPssKb` | {'int': 8136} |
| `uaGovernorPssKb` | {'int': 8136} |
| `unrecognizedNodeProcesses` | {'int': 8136} |
| `unrecognizedNodePssKb` | {'int': 8136} |
| `webBotAuthPssKb` | {'int': 8136} |
| `windowRouterPssKb` | {'int': 8136} |
| `xfcePanelPssKb` | {'int': 8136} |
| `xvfbPssKb` | {'int': 8136} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1797} |
| `kind` | {'str': 1797} |
| `source` | {'str': 1797} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8136 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
