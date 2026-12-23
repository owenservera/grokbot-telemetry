# sandbox_telemetry_parse — 2026-12-23 06:09:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8284360 lines=17966
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8081 |
| `process_role_sample` | 8081 |
| `store_fuse_start` | 1792 |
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
| `chromeBrowserPssKb` | {'int': 8081} |
| `chromeGpuPssKb` | {'int': 8081} |
| `chromeOtherPssKb` | {'int': 8081} |
| `chromeProcesses` | {'int': 8081} |
| `chromeProfiles` | {'int': 8081} |
| `chromeRendererMaxPssKb` | {'int': 8081} |
| `chromeRendererPssKb` | {'int': 8081} |
| `chromeRenderers` | {'int': 8081} |
| `chromeTabs` | {'int': 8081} |
| `chromeTabsProbedProfiles` | {'int': 8081} |
| `chromeUtilityPssKb` | {'int': 8081} |
| `desktopPssKb` | {'int': 8081} |
| `hostPssKb` | {'int': 8081} |
| `kind` | {'str': 8081} |
| `memAvailableKb` | {'int': 8081} |
| `memTotalKb` | {'int': 8081} |
| `otherPssKb` | {'int': 8081} |
| `processes` | {'int': 8081} |
| `pssFallbackProcesses` | {'int': 8081} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8081} |
| `boundedLogPssKb` | {'int': 8081} |
| `boxNodeOtherPssKb` | {'int': 8081} |
| `cookiePersistPssKb` | {'int': 8081} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8081} |
| `execDaemonWindowProcesses` | {'int': 8081} |
| `execDaemonWindowPssKb` | {'int': 8081} |
| `kind` | {'str': 8081} |
| `playwrightServerPssKb` | {'int': 8081} |
| `playwrightWorkerPssKb` | {'int': 8081} |
| `sandHostPssKb` | {'int': 8081} |
| `sessionSyncPssKb` | {'int': 8081} |
| `supervisorPssKb` | {'int': 8081} |
| `uaGovernorPssKb` | {'int': 8081} |
| `unrecognizedNodeProcesses` | {'int': 8081} |
| `unrecognizedNodePssKb` | {'int': 8081} |
| `webBotAuthPssKb` | {'int': 8081} |
| `windowRouterPssKb` | {'int': 8081} |
| `xfcePanelPssKb` | {'int': 8081} |
| `xvfbPssKb` | {'int': 8081} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1792} |
| `kind` | {'str': 1792} |
| `source` | {'str': 1792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8081 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
