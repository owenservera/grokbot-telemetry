# sandbox_telemetry_parse — 2026-12-16 12:44:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3630373 lines=7932
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3539 |
| `process_role_sample` | 3539 |
| `store_fuse_start` | 844 |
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
| `chromeBrowserPssKb` | {'int': 3539} |
| `chromeGpuPssKb` | {'int': 3539} |
| `chromeOtherPssKb` | {'int': 3539} |
| `chromeProcesses` | {'int': 3539} |
| `chromeProfiles` | {'int': 3539} |
| `chromeRendererMaxPssKb` | {'int': 3539} |
| `chromeRendererPssKb` | {'int': 3539} |
| `chromeRenderers` | {'int': 3539} |
| `chromeTabs` | {'int': 3539} |
| `chromeTabsProbedProfiles` | {'int': 3539} |
| `chromeUtilityPssKb` | {'int': 3539} |
| `desktopPssKb` | {'int': 3539} |
| `hostPssKb` | {'int': 3539} |
| `kind` | {'str': 3539} |
| `memAvailableKb` | {'int': 3539} |
| `memTotalKb` | {'int': 3539} |
| `otherPssKb` | {'int': 3539} |
| `processes` | {'int': 3539} |
| `pssFallbackProcesses` | {'int': 3539} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3539} |
| `boundedLogPssKb` | {'int': 3539} |
| `boxNodeOtherPssKb` | {'int': 3539} |
| `cookiePersistPssKb` | {'int': 3539} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3539} |
| `execDaemonWindowProcesses` | {'int': 3539} |
| `execDaemonWindowPssKb` | {'int': 3539} |
| `kind` | {'str': 3539} |
| `playwrightServerPssKb` | {'int': 3539} |
| `playwrightWorkerPssKb` | {'int': 3539} |
| `sandHostPssKb` | {'int': 3539} |
| `sessionSyncPssKb` | {'int': 3539} |
| `supervisorPssKb` | {'int': 3539} |
| `uaGovernorPssKb` | {'int': 3539} |
| `unrecognizedNodeProcesses` | {'int': 3539} |
| `unrecognizedNodePssKb` | {'int': 3539} |
| `webBotAuthPssKb` | {'int': 3539} |
| `windowRouterPssKb` | {'int': 3539} |
| `xfcePanelPssKb` | {'int': 3539} |
| `xvfbPssKb` | {'int': 3539} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 844} |
| `kind` | {'str': 844} |
| `source` | {'str': 844} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3539 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
